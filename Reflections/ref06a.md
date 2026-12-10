# Reflection 06a — The Analytical Engine (DuckDB)

## Take-away
I learned that SQLite and DuckDB are suited to different tasks. SQLite performed better for individual inserts and lookups, while DuckDB was much faster for analytical queries.

## What was good?
Working with two million rows helped me see the difference clearly. DuckDB completed the analytical queries in a median of 20.52 ms, compared with 1,927.20 ms in SQLite.

## What was difficult?
I ran into encoding problems because the source data used CP1252 instead of UTF-8. I fixed this by decoding the data correctly and exporting it as UTF-8. I also had to work around a limitation when creating a view over Parquet files.

## Exploration and show stoppers
I exported the data to Parquet and tested Zstandard compression. The file size changed only slightly, from 1,441,430 to 1,438,857 bytes.

## Interaction with peers and instructors
I mainly worked through the technical problems using the course materials and an LLM. I did not have any specific peer or instructor interactions to report for this module.

## How did you verify AI suggestions?
I checked that both databases contained two million rows and that their query results matched. I also ran the benchmarks several times and compared the median times.

## Help and extra work
I used EXPLAIN ANALZYE to understand DuckDB's query execution and identify where time was spent. This helped me better understand why DuckDB performed well on analytical workloads.