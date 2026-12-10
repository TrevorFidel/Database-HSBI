# Reflection 04 — Data Integrity, Constraints, and Edge Triggers

## Take-away
I learned how database constraints and triggers help keep data accurate and consistent. I also saw how these features affect database performance.

## What was good?
Testing NOT NULL, UNIQUE, CHECK, and foreign key constraints helped me understand how to prevent invalid data. I also liked using triggers to create alarms and keep an audit trail.

## What was difficult?
Handling NULL values in CHECK constraints and working with CSV imports took some trial and error. I also had difficulties with SQLite permissions and read-only access.

## Exploration and show stoppers
I compared inserting 10,000 rows with and without a trigger. The insert took 0.069 seconds without the trigger and 0.086 seconds with it, showing a small performance cost.

## Interaction with peers and instructors
I mainly used the course materials and an LLM when I needed help understanding constraints and writing triggers.

## How did you verify AI suggestions?
I tested the SQL myself. I imported the same CSV twice to check that UPSERT did not create duplicates, and tested that read-only access allowed queries but rejected changes.

## Help and extra work
I also explored SQLite file permissions and compared them with access control in server databases such as PostgreSQL.