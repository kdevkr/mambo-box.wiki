> https://www.postgresql.org/docs/current/using-explain.html

```pgsql
EXPLAIN SELECT * FROM "user";
EXPLAIN ANALYZE SELECT * FROM "user";
EXPLAIN (ANALYZE, FORMAT JSON) SELECT * FROM "user";
```

- [PostgreSQL execution plan visualizer](https://explain.dalibo.com/)
- [PostgreSQL이 사용하는 대표 Scan과 그 Cost](https://postgresql.kr/blog/pg_scan_cost.html)
- [EXPLAIN ANALYZE vs ANALYSE](https://stackoverflow.com/a/40945476) (MySQL 에서도 ANALYZE 라는 키워드를 사용함)
- [PostgreSQL SCAN Types](https://pganalyze.com/docs/explain/scan-nodes)
- [PostgreSQL 기본 개념 및 성능 개선 노하우](https://github.com/junhkang/postgresql)
- [PostgreSQL의 슬로우 쿼리에 대처하기](https://hyperconnect.github.io/2020/08/31/improve-slow-query.html)
- [Understanding PostgreSQL EXPLAIN Output](https://github.com/orgs/supabase/discussions/22839)

#### PostgreSQL Table Scan Types
https://pganalyze.com/docs/explain/scan-nodes

- Sequential Scan
- Index Scan (with backward)
- Index Only Scan
- Bitmap Index Scan
- Bitmap Heap Scan

