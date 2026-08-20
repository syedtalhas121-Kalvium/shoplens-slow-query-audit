# ShopLens — Query Performance Audit

**Investigated by:** Manus AI  
**Date:** 2026-08-20  
**Database:** PostgreSQL 16, database `shoplens_retry`  
**Database row counts at time of audit:**

| Table | Rows |
|---|---:|
| `Product` | 50,000 |
| `Order` | 25,000 |
| `User` | 5,000 |
| `Activity` | 100,000 |

This audit was performed against the unmodified schema and routes. Prisma query-event logging was enabled temporarily to capture the generated SQL, then the logged statements were run directly with `EXPLAIN ANALYZE`. The outputs below are the complete PostgreSQL responses, including planning and execution times.

---

## Query 1 — `GET /api/products?category=electronics`

### The SQL (from Prisma query log)

```sql
SELECT "public"."Product"."id", "public"."Product"."name", "public"."Product"."category", "public"."Product"."price", "public"."Product"."description", "public"."Product"."imageUrl", "public"."Product"."metadata", "public"."Product"."createdAt", "public"."Product"."updatedAt"
FROM "public"."Product"
WHERE "public"."Product"."category" = $1
ORDER BY "public"."Product"."createdAt" DESC
OFFSET $2
```

Parameters captured: `[$1 = "electronics", $2 = 0]`.

### EXPLAIN ANALYZE Output

```text
                                                             QUERY PLAN                                                             
------------------------------------------------------------------------------------------------------------------------------------
 Gather Merge  (cost=12815.14..14766.17 rows=16722 width=1093) (actual time=25.039..40.892 rows=20095 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   ->  Sort  (cost=11815.11..11836.02 rows=8361 width=1093) (actual time=21.707..24.532 rows=6698 loops=3)
         Sort Key: "createdAt" DESC
         Sort Method: external merge  Disk: 7824kB
         Worker 0:  Sort Method: external merge  Disk: 6608kB
         Worker 1:  Sort Method: external merge  Disk: 7088kB
         ->  Parallel Seq Scan on "Product"  (cost=0.00..7266.42 rows=8361 width=1093) (actual time=0.031..8.762 rows=6698 loops=3)
               Filter: (category = 'electronics'::text)
               Rows Removed by Filter: 9968
 Planning Time: 0.565 ms
 Execution Time: 42.965 ms
(13 rows)

```

### Key Metrics from the Plan

| Metric | Evidence |
|---|---|
| Node type | `Gather Merge` over `Parallel Seq Scan` on `Product`, followed by an external-merge sort |
| Estimated total cost | `14766.17` |
| Actual execution time | `42.965 ms` |
| Rows returned | `20095` |
| Rows removed by filter | `9968` per worker; the parallel scan reports `3` loops |
| Row width | `1093` bytes |

### Bottleneck

This query is slow because it performs a **parallel sequential scan** on the 50,000-row `Product` table, removing **9,968 rows per worker** for the unindexed `category` predicate, while sorting wide **1,093-byte** rows with an external merge before returning 20,095 products.

### Proposed Fix

Add an index for the filtered column in `schema.prisma`:

```prisma
model Product {
  // existing fields...
  category String

  @@index([category])
}
```

If the endpoint contract permits a narrower response, also replace the implicit `SELECT *` with an explicit projection:

```js
const products = await prisma.product.findMany({
  where: { category },
  orderBy: { createdAt: 'desc' },
  select: {
    id: true,
    name: true,
    category: true,
    price: true,
    createdAt: true,
  },
});
```

### Why This Fix Addresses the Bottleneck

`@@index([category])` gives PostgreSQL a direct access path for the `WHERE category = 'electronics'` predicate instead of reading all 50,000 rows. The explicit `select` is a complementary payload fix: it avoids transporting the large `description` and JSON `metadata` fields when the response does not require them, reducing the `width=1093` cost and the likelihood of disk-backed sorting.

---

## Query 2 — `GET /api/orders/recent`

The route makes one query for the 20 newest orders and then calls `findUnique` once for each order’s user. In this run Prisma’s request-level batching combined those 20 lookups into one `IN (...)` statement, so both statements are documented below. The application-level repeated relation lookup is still the pattern that should be replaced with a relation query.

### The SQL (from Prisma query log)

**2a. Initial order query**

```sql
SELECT "public"."Order"."id", "public"."Order"."userId", "public"."Order"."total", "public"."Order"."status", "public"."Order"."createdAt"
FROM "public"."Order"
WHERE 1=1
ORDER BY "public"."Order"."createdAt" DESC
LIMIT $1
OFFSET $2
```

Parameters captured: `[$1 = 20, $2 = 0]`.

**2b. Batched form of the 20 repeated user lookups**

```sql
SELECT "public"."User"."id", "public"."User"."email", "public"."User"."name", "public"."User"."bio", "public"."User"."avatar", "public"."User"."settings", "public"."User"."createdAt"
FROM "public"."User"
WHERE "public"."User"."id" IN ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14,$15,$16,$17,$18,$19,$20)
OFFSET $21
```

Parameters captured: the 20 user IDs from the newest orders, followed by `$21 = 0`. Prisma’s source-level calls are `findUnique({ where: { id: order.userId } })` repeated once per order, which is why the route has 20 relation lookups per request even though the captured engine output is batched.

### EXPLAIN ANALYZE Output — 2a. Initial order query

```text
                                                       QUERY PLAN                                                       
------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=1261.24..1261.29 rows=20 width=76) (actual time=4.513..4.518 rows=20 loops=1)
   ->  Sort  (cost=1261.24..1323.74 rows=25000 width=76) (actual time=4.511..4.513 rows=20 loops=1)
         Sort Key: "createdAt" DESC
         Sort Method: top-N heapsort  Memory: 29kB
         ->  Seq Scan on "Order"  (cost=0.00..596.00 rows=25000 width=76) (actual time=0.013..1.947 rows=25000 loops=1)
 Planning Time: 0.379 ms
 Execution Time: 4.554 ms
(7 rows)

```

### EXPLAIN ANALYZE Output — 2b. Batched user lookup

```text
                                                                                                                                                                                                                                                                                   QUERY PLAN                                                                                                                                                                                                                                                                                   
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using "User_pkey" on "User"  (cost=0.28..76.14 rows=20 width=1001) (actual time=0.066..0.226 rows=20 loops=1)
   Index Cond: (id = ANY ('{cmt1ephi702oaqhj3dwhdntq9,cmt1ephh400tqqhj3tsj6u4na,cmt1ephhp01tnqhj33na48qqe,cmt1ephgy00j4qhj3hwihycsy,cmt1ephhx025zqhj3n6wrn1w7,cmt1ephha0154qhj3oi2eo598,cmt1ephie02zdqhj31t38e6qi,cmt1ephht020qqhj38twhf6ql,cmt1ephim03d2qhj33h58nfp3,cmt1ephic02vyqhj3nocru80s,cmt1ephij037rqhj3b8y6x218,cmt1ephi602lgqhj3ham0w736,cmt1ephi402hnqhj3j8ny6dja,cmt1ephi702oeqhj3e58tdgbf,cmt1ephgx00hbqhj35339k09w,cmt1ephiu03rcqhj3nwvt9y93,cmt1ephhj01k8qhj3ojnqcg62,cmt1ephik038wqhj3ct8ibnyr,cmt1ephhm01p1qhj3xlpqlibf,cmt1ephi202ebqhj37d178n3r}'::text[]))
 Planning Time: 0.463 ms
 Execution Time: 0.252 ms
(4 rows)

```

### Key Metrics from the Plans

| Metric | Evidence |
|---|---|
| Node type | Initial query: `Seq Scan` plus top-N sort; user lookup: `Index Scan using "User_pkey"` |
| Estimated total cost | Initial query `1323.74`; user lookup `76.14` |
| Actual execution time | Initial query `4.554 ms`; user lookup `0.252 ms` |
| Rows returned | Initial query `20`; user lookup `20` |
| Rows removed by filter | No filter-removal line; the initial scan reads all `25,000` orders |
| Repeated relation calls | `20` source-level `findUnique` calls per request, batched to one `IN` query in this capture |

### Bottleneck

This endpoint contains an application-level **N+1 relation pattern** that issues **20** user lookups for the 20 returned orders, while the initial order query performs a sequential scan of all **25,000** orders to sort them by `createdAt`; in this capture Prisma batches the lookups into one indexed query, so the database plan exposes the missing order sort index more clearly than a literal 20-query sequence.

### Proposed Fix

Replace the per-order `findUnique` loop with a relation query and select only the response fields:

```js
const orders = await prisma.order.findMany({
  take: 20,
  orderBy: { createdAt: 'desc' },
  include: {
    user: {
      select: {
        name: true,
        email: true,
      },
    },
  },
});
```

Because the endpoint always sorts by newest order, add the supporting index in `schema.prisma` as a separate follow-up change after this audit:

```prisma
model Order {
  // existing fields...
  createdAt DateTime @default(now())

  @@index([createdAt])
}
```

### Why This Fix Addresses the Bottleneck

`include: { user: { select: { name: true, email: true } } }` expresses the relationship as one intentional relational read and avoids fetching the user’s wide `bio` and `settings` values that are not returned. The `@@index([createdAt])` proposal gives PostgreSQL an ordered access path for the `ORDER BY ... LIMIT 20` request, replacing the `Seq Scan` of 25,000 orders and the top-N sort shown in the plan.

---

## Query 3 — `GET /api/users/:id/activity`

### The SQL (from Prisma query log)

```sql
SELECT "public"."Activity"."id", "public"."Activity"."userId", "public"."Activity"."type", "public"."Activity"."data", "public"."Activity"."metadata", "public"."Activity"."notes", "public"."Activity"."createdAt"
FROM "public"."Activity"
WHERE "public"."Activity"."userId" = $1
ORDER BY "public"."Activity"."createdAt" DESC
OFFSET $2
```

Parameters captured: `[$1 = "cmt1ephgm0000qhj3d5b67ltj", $2 = 0]`.

### EXPLAIN ANALYZE Output

```text
                                                     QUERY PLAN                                                     
--------------------------------------------------------------------------------------------------------------------
 Sort  (cost=25144.43..25144.48 rows=20 width=1742) (actual time=56.444..56.449 rows=16 loops=1)
   Sort Key: "createdAt" DESC
   Sort Method: quicksort  Memory: 53kB
   ->  Seq Scan on "Activity"  (cost=0.00..25144.00 rows=20 width=1742) (actual time=3.727..56.333 rows=16 loops=1)
         Filter: ("userId" = 'cmt1ephgm0000qhj3d5b67ltj'::text)
         Rows Removed by Filter: 99984
 Planning Time: 0.432 ms
 Execution Time: 56.482 ms
(8 rows)

```

### Key Metrics from the Plan

| Metric | Evidence |
|---|---|
| Node type | `Seq Scan` on `Activity`, followed by an in-memory `Sort` |
| Estimated total cost | `25144.48` |
| Actual execution time | `56.482 ms` |
| Rows returned | `16` |
| Rows removed by filter | `99984` |
| Row width | `1742` bytes |

### Bottleneck

This query is slow because it performs a **sequential scan** of the 100,000-row `Activity` table, removes **99,984 rows** to return only **16**, and fetches a wide **1,742-byte** row for every matching activity before sorting by `createdAt`.

### Proposed Fix

Add a composite index that matches both the filter and sort:

```prisma
model Activity {
  // existing fields...
  userId    String
  createdAt DateTime @default(now())

  @@index([userId, createdAt])
}
```

If the API does not need the large text and JSON fields, narrow the Prisma projection:

```js
const activities = await prisma.activity.findMany({
  where: { userId: id },
  orderBy: { createdAt: 'desc' },
  select: {
    id: true,
    userId: true,
    type: true,
    data: true,
    createdAt: true,
  },
});
```

### Why This Fix Addresses the Bottleneck

The composite index lets PostgreSQL seek directly to one user’s activities in the requested time order, avoiding the scan that discarded 99,984 rows and reducing sort work. The explicit `select` prevents unused `metadata` and `notes` text from inflating the 1,742-byte row width and the response payload. These are proposed follow-up fixes only; this submission contains the audit document and no schema or route changes.

---

## Conclusion

The evidence rules out a generic infrastructure diagnosis. Query 1 and Query 3 both show sequential access paths on large tables with substantial filter waste, while Query 2 combines a source-level repeated relation lookup with a full scan-and-sort of 25,000 orders. The appropriate next step is to implement and benchmark the named indexes, relation query, and projections in a separate change after this audit has been reviewed.

## References

[1]: https://www.postgresql.org/docs/current/sql-explain.html "PostgreSQL Documentation — EXPLAIN"
[2]: https://www.prisma.io/docs/orm/prisma-client/observability-and-logging/logging "Prisma Documentation — Logging"
[3]: https://www.prisma.io/docs/orm/v6/prisma-client/queries/relation-queries "Prisma Documentation — Relation queries"
