# Warranty Repair Database

A PostgreSQL database for an electronics repair centre, covering a repair from intake to return. It has 12 tables, transactional operations, integrity tests and index analysis.

Team project of three, Kyiv School of Economics, 2026.

## My contribution (Anastasiia Novytska)

- **Business queries** (`04_queries.sql`): repair queue, parts used, technician results. Each finished job is matched with the first inspection after it, so a repeated repair is not credited to the first technician.
- **Concurrency** (`05_concurrency.sql`): two sessions compete for the last part. `SELECT ... FOR UPDATE` makes the second one wait, then see that nothing is left.
- **Integrity tests** (`06_integrity_tests.sql`): four invalid writes that the database must reject.
- **Performance** (`07_performance.sql`): query plans before and after indexing, on 60,000 generated repairs.

Schema and test data: Sofiia Shevchenko. Transactional operations: Kateryna Ponomarenko.

## Index results

Single runs on PostgreSQL 18:

| Query | Before | After | Plan change |
|---|---|---|---|
| Repair history of one device | 1.181 ms, 621 buffers | 0.021 ms, 3 buffers | Seq Scan → Bitmap Index Scan |
| Repair queue | 6.915 ms | 5.291 ms | Seq Scan on work orders → Index Only Scan |

The queue gains little: it still scans all repairs and looks up a device for each of the 1,874 rows. Its partial index covers only waiting jobs and takes 64 kB.

## Run

```bash
createdb repair_service
psql -d repair_service -f sql/schema.sql
psql -d repair_service -f sql/data.sql
psql -d repair_service -f 04_queries.sql
psql -d repair_service -f 06_integrity_tests.sql   # errors are expected
psql -d repair_service -f 07_performance.sql       # generates 60,000 repairs
```

For `05_concurrency.sql`, open two sessions and follow the steps in the comments.

## Reports

Full reports, in Ukrainian: `main_report.md`, `report_queries_concurrency.md`, `report_scenerio.md`.
