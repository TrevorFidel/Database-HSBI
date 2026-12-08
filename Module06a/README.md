# Module 6a — The Analytical Engine (DuckDB)

This module explores the difference between operational and analytical database workloads by moving historical reporting data from SQLite into Parquet and querying it with DuckDB.

## Learning Goals

- Export historical SQLite data into Parquet reproducibly.
- Compare SQLite and DuckDB analytical query performance.
- Interpret DuckDB `EXPLAIN ANALYZE` output.
- Identify when DuckDB is not the appropriate database engine.
- Recommend a strategy for analytical data refresh and validation.

## My Work and Evidence

| Task | What I worked on | Evidence |
|---|---|---|
| Build historical dataset | Created a SQLite history database containing 2 million rows. | [Preparation script](prepare.py) · [Preparation results](pictures/prepare-py-results.png) |
| Export to Parquet | Exported the historical dataset and verified the row count. | [Export script](export_parquet.py) · [DuckDB notes](duckdb-notes.md) |
| Performance comparison | Compared SQLite and DuckDB using seven interleaved runs. | [Benchmark script](benchmark.py) · [Median benchmark results](pictures/benchmark_median_results.png) |
| Query plan analysis | Examined DuckDB operators and their execution times. | [Explain plan script](explain_plan.py) · [Explain output](explain-output.txt) · [DuckDB explain screenshot](pictures/duckdb_explain_output.png) |
| OLTP vs OLAP boundary | Compared individual inserts and lookups, including SQLite batch inserts. | [Boundary script](boundary.py) · [Boundary test results](pictures/boundary_results.png) |
| Decision memo | Recommended which workloads should remain in SQLite and move to DuckDB. | [Decision memo](memo-to-lea-and-yasmin.md) |
| Compression comparison | Compared original and Zstandard Parquet file sizes. | [DuckDB notes](duckdb-notes.md) · [Storage performance evidence](pictures/storage_perfomance_evidence.png) |
## Key Results

- The analytical query returned matching results in SQLite and DuckDB.
- SQLite median query time: 1,927.20 ms.
- DuckDB median query time: 20.52 ms.
- DuckDB was approximately 93.9 times faster for the tested analytical query.
- The original Parquet file was 1,441,430 bytes; the Zstandard copy was 1,438,857 bytes.
- Individual inserts and point lookups were substantially faster in SQLite than DuckDB in the boundary test.

## Key Takeaways

SQLite is suitable for operational workloads involving frequent individual transactions and point lookups. DuckDB is better suited to analytical workloads involving large scans, aggregations and historical reporting. Parquet provides a compact analytical copy, but its freshness must be managed through a reliable refresh and validation process.

## Navigation

- [Duckdb-notes](duckdb-notes.md) — Technical notes and task results.
- [memo-to-lea-and-Yasmin](memo-to-lea-and-yasmin.md) — Analytical database recommendation.
- [explain-output.txt](explain-output.txt) — Query execution plan evidence.
- [prepare.py](prepare.py) — Historical dataset preparation.
- [export_parquet.py](export_parquet.py) — Parquet export.
- [benchmark.py](benchmark.py) — SQLite and DuckDB performance comparison.
- [boundary.py](boundary.py) — OLTP versus OLAP boundary test.
  
**Module06a — Reflection:** [[ref06a](../Reflections/ref06a.md)]

**Previous Module — Module 05:** [[Module05](../Module05/README.md)]

**Next Module — Module 6b:** [[Module06](README.md)]
