# Module 7 – Final Project: ZimScout

[Team repository](https://github.com/tmuswere/zimfootball-data) · [My integrity implementation](https://github.com/tmuswere/zimfootball-data/blob/main/sql/03_integrity.sql) · [Reflection 7](../Reflections/ref07.md)

## The story and project idea

Our final project was ZimScout, a football database and website designed to help scouts discover and compare football talent in Zimbabwe.

A fictional football scout called Tendai needs to identify promising players without attending every match. The database allows him to compare player performances, examine club histories and make informed decisions about which players to shortlist.

Our first query focuses on identifying strikers with the highest goals per 90 minutes in a selected season. The website also supports player comparisons, match results, league standings and transfer histories.

Due to limited access to football statistics, we used reproducible synthetic data generated using Python. The club names are real, but the player profiles, registrations, fixtures and results are fictional and intended for academic purposes.

## Learning goals and evidence

1. **Translate a user's problem into a database schema, query and interface.** — [ER diagram](https://github.com/tmuswere/zimfootball-data/blob/main/docs/erd.md) · [Application queries](https://github.com/tmuswere/zimfootball-data/blob/main/queries.py)

2. **Build a reproducible and idempotent ingestion pipeline.** — [Data generator](https://github.com/tmuswere/zimfootball-data/blob/main/scripts/generate_data.py) · [Member 2 repeat-import verification](https://github.com/tkiio/Databases-Portfolio/blob/main/Module07/docs/replay-results.txt)

3. **Evaluate database performance using query plans and timing.** — [Index evidence](docs/evidence.md#1-index)

4. **Enforce domain rules and secure external inputs.** — [Integrity rules](https://github.com/tmuswere/zimfootball-data/blob/main/sql/03_integrity.sql) · [Integrity tests](https://github.com/tmuswere/zimfootball-data/blob/main/tests/test_integrity.py) · [Security evidence](docs/evidence.md#2-injection)

5. **Demonstrate the system and defend my individual contribution.** — [Integrity evidence](docs/evidence.md#3-integrity) · [My reflection](../Reflections/ref07.md)

## Team and roles

Two pods came together to develop ZimScout. The responsibilities were divided as follows:

| Pod | Member | Responsibility |
|---|---|---|
| My pod | Trevor Kiio | M2 – Synthetic data generation and dataset testing |
| My pod | **Trevor Fidel Nyongesa (me)** | **M3 – Integrity rules, triggers and validation tests** |
| My pod | Ryan Reilly Oduory | M4 – SQL reporting and player statistics |
| Other pod | Trevor Muswere | M1 – Schema design, relationships and validation models |
| Other pod | Tinashe Chigasa | M5 – Indexing, normalization and frontend contributions |
| Other pod | Rachel Machiya | M6 – DuckDB, Parquet, JSON and analytical exports |
| Other pod | Tashinga Chiketa | M7 – Integration, dependencies and application delivery |

Trevor Muswere provided the main database schema and project repository, while Tashinga Chiketa coordinated the integration of the different components. My responsibility was ensuring that the database maintained consistent and valid records.

Separate Product Owner, process keeper and pod lead appointments are not documented in the available project records.

## The plan and outcome

The following table summarises the project requirements, individual responsibilities and development milestones.

| Requirement | Contributor(s) | Milestone |
|---|---|---|
| Relational schema and foreign keys | Trevor Muswere | Schema preparation – 10 Dec |
| Reproducible data generation | Trevor Kiio | Generator and seed – 10 Dec |
| Indexing and query performance | Tinashe Chigasa | Performance experiments – 12 Dec |
| Integrity rules and automation | Trevor Nyongesa | Eight-table integrity integration – 13 Dec |
| Parameterized queries and safe input | Ryan Reilly Oduory, Tashinga Chiketa | Query and frontend integration – 14 Dec |
| Performance and storage evaluation | Tinashe Chigasa, Rachel Machiya | Analytical verification – 15 Dec |
| Application interface and integration | Tashinga Chiketa and the team | Website and unified tests – 14–15 Dec |

The operational database uses SQLite, while analytical data is exported to Parquet for DuckDB experiments.

Live football scores, external APIs, user authentication, production hosting and administrative data entry were excluded from the project scope.

## My contribution as Member 3

My main responsibility was implementing database integrity rules and validation mechanisms. The objective was to ensure that invalid football records could not enter the database and compromise the reliability of player statistics and reports.

I worked with SQL constraints and triggers to enforce rules involving player registrations, match appearances, season dates and match events.

### Integrity rules

| Integrity rule | Purpose |
|---|---|
| Registration overlap | Prevent conflicting registration periods for the same player |
| Player eligibility | Prevent unregistered players from appearing in matches |
| Team validation | Ensure players represent an appropriate participating team |
| Match date validation | Ensure matches take place within the correct season |
| Appearance validation | Prevent appearances in matches that have not been played |
| Score consistency | Identify discrepancies between recorded scores and match events |
| Assist validation | Identify inconsistent assist records |
| Registration protection | Prevent registration changes that invalidate existing appearances |
| Season protection | Prevent season changes that invalidate existing match dates |

Simple constraints are useful for validating individual values, while triggers allow more complex rules involving relationships between multiple tables to be enforced.

For example, the `player_spell` table stores a player's registration history. An overlap trigger prevents conflicting registration periods, ensuring that transfers and historical club information remain consistent.

### My implementation files

- [SQL integrity rules and triggers](https://github.com/tmuswere/zimfootball-data/blob/main/sql/03_integrity.sql)
- [Integrity validation tests](https://github.com/tmuswere/zimfootball-data/blob/main/tests/test_integrity.py)
- [Relational database schema](https://github.com/tmuswere/zimfootball-data/blob/main/sql/01_schema.sql)

### Integrity testing and verification

The integrated project contains 13 integrity tests covering different validation scenarios.

| Test | Recorded result |
|---|---|
| Overlapping registration insertion | Passed |
| Overlapping registration update | Passed |
| Unregistered player appearance | Passed |
| Incorrect team appearance | Passed |
| Match date validation | Passed |
| Match insertion date validation | Passed |
| Appearance in a scheduled match | Passed |
| Score discrepancy | Passed |
| Assist mismatch | Passed |
| Cancellation of an existing match | Passed |
| Deletion of a registration | Passed |
| Shortening a season | Passed |
| Compatibility with the synthetic dataset | Passed |
| **Total** | **13/13 passed** |

These results are documented in the [integrated project test log](https://github.com/tkiio/Databases-Portfolio/blob/main/Module07/docs/test-results.txt), recorded by Member 2 during a fresh project rebuild.

The complete project passed 83 automated tests, including the integrity tests.

## Problems we faced

The biggest challenge was integrating our individual contributions. Some of the initial reference packages used a twelve-table schema, while our main repository used eight core tables.

This created compatibility issues because some queries, triggers and data generation scripts referred to tables or columns that did not exist in the shared database. Examples included references to `competition_season` and `match.status`.

From my side, the integrity rules needed to be adapted to the eight-table schema while maintaining their intended functionality. It was also important to ensure that the triggers did not reject valid synthetic records generated by Member 2.

Another interesting integration issue was identified during Member 2's repeat-import experiment. The registration overlap trigger rejected an insertion even when `ON CONFLICT DO NOTHING` was used. The issue was addressed in the separate replay script by checking existing records before attempting another insertion.

Working with Trevor Kiio and Ryan Reilly Oduory showed me the importance of agreeing on a common schema early and testing individual contributions against the actual shared database.

The final application contains eight core relational tables and an additional table for optional JSON metadata.

## Running the project

From a fresh clone of the [team repository](https://github.com/tmuswere/zimfootball-data), install the dependencies and build the database:

```bash
uv sync
uv run python scripts/init_db.py
uv run python scripts/export_parquet.py
```

The initialization process loads the database schema, integrity rules, synthetic data, views, indexes and JSON extension in the required order.

The team uses a reproducible fresh-database build. The original SQL seed is not independently idempotent when executed repeatedly against an already populated database.

### Integrity verification

To run the integrity tests separately:

```bash
uv run python -m unittest discover -s tests -p "test_integrity.py" -v
```

To run the complete integrated test suite:

```bash
uv run python -m unittest discover -s tests -v
```

The integrity tests verify that invalid operations are rejected or detected and that valid synthetic data remains compatible with the implemented rules.

Further details are provided in my [evidence documentation](evidence.md).

### Running the application

Start the Flask application:

```bash
uv run python app.py
```

The website is available at [http://127.0.0.1:5000](http://127.0.0.1:5000).

The database can also be explored using Datasette:

```bash
uv run datasette data/zimfootball.db -p 8000 -o
```

## Final outcome

The individual contributions were successfully integrated into a working football database and website.

My contribution helped maintain the consistency of player registrations, appearances and match information. The project improved my understanding of database-level validation, triggers, constraints and the importance of integration testing.

For the final presentation, my focus is explaining the integrity rules, demonstrating how invalid records are rejected and discussing the challenges of adapting the triggers to the shared database schema.

## Reflection on Database Fair

Here is what I observed and noted for the Database Fair held on the 17th December 2026.
[Database-Fair-Reflection](../Reflections/ref08fair.md)

[Module 7 handout](https://github.com/iotempire/iotempire-teaching/blob/main/full-classes/hsbi-databases-10d/modules/07-final-project-studio.md) · [Portfolio home](README.md)