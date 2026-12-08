# Module 1 — Introduction to Databases

This page includes my notes for Module 1 and proof for the HSBI Database course.

## 1. Learning Goals

By the end of the Module, you can:

- Explain how this class works — the CBL/PBL philosophy, the portfolio-based project work assessment, and the "moving bar" of a first-time course.
- Set up your personal GitHub portfolio from the course template, with a clean first commit and a `.gitignore` that keeps databases and secrets out of Git.
- Set up the entire toolchain reproducibly with `uv` — one fixed Python plus SQLite, DuckDB, Datasette, and more — on Windows, macOS, or Linux, and verify it.
- Explain — with a measurement, not a slide — the difference between an embedded database and a client/server database, and why most local apps should not run a server.
- Load real rows into SQLite and query them from Python using bound parameters.
- Take a first LLM-generated query, run it, and begin the habit that defines this course: verify before you trust.

## 3. Task Personal Profile

Name: Nyongesa, Trevor Fidel.  
Age: 22 year old student at HSBI taking Mechatronics and Automation Engineering.  
Nationality: Kenyan.  
Programming experience: I have interacted with Kotlin, Python, CPP and Javascript for android apps and website development. I currently don't have any previous MCU knowledge but very eager to learn and get the knowledge. From the course i would want to navigate around databases and SQL. I find data a very crucial aspect in our life that with the correct data alot can be done.

## 4. LLM Explanation

I asked ChatGPT to generate a SQL query that calculates the average spindle load for each machine using readings taken after 18:00. The query executed successfully and returned one average per machine, ordered from highest to lowest. The execution plan helps me understand whether SQLite scans the readings table. I also tested the risk of using `LIKE '%18%'` instead of a proper time filter, because matching text anywhere in a timestamp can include readings that do not meet the intended time condition. This task showed me that LLM-generated SQL can be useful, but I must run it, inspect its execution plan, and test possible mistakes before trusting the results.

[LLM explanation](llm-query-reflection.md)

## My Work and Evidence

| Task | What I worked on | Evidence |
|---|---|---|
| 1 — Portfolio and environment setup | Set up my GitHub portfolio and configured the development environment using `uv`. | [UV setup confirmation](uv-check.py) |
| 2 — Database fundamentals | Explored embedded and client/server databases and learned their differences and practical use cases. | [Database Fundamentals](query_telemetry.py)  |
| 3 — SQLite and Python queries | Loaded real data into SQLite and practised querying it from Python using bound parameters. | [SQLite query telemetry](query_telemetry.py) |
| 4 — LLM-generated SQL and verification | Tested an LLM-generated SQL query, inspected its execution plan and considered potential query mistakes. | [LLM-generated query reflection](llm-query-reflection.md) |


## Navigation

**Portfolio Home:** [Home](../README.md)

**Module 1 — UV Setup:** [uv-check.py](uv-check.py)

**Module 1 — SQLite Query Telemetry:** [query_telemetry.py](query_telemetry.py)

**Module 1 — LLM Query Reflection:** [llm-query-reflection.md](llm-query-reflection.md)

**Module 1 — Reflection:** [ref01](../Reflections/ref01.md)

**Next Module — Module 2:** [Module02](../Module02/README.md)