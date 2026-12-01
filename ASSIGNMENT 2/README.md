# Assignment 2 — PostgreSQL as SQL + NoSQL: Working with JSONB

## Overview
This assignment demonstrates how PostgreSQL supports both relational SQL operations and flexible NoSQL-style data storage using the JSONB data type.

## Objectives
- Understand the difference between JSON and JSONB.
- Learn how PostgreSQL combines relational and non-relational data.
- Explore JSONB operators.
- Understand GIN indexing and its role in query performance.
- Compare PostgreSQL with JSONB and MongoDB.

## Part A — Conceptual Questions
1. Difference between JSON and JSONB.
2. How PostgreSQL works as both SQL and NoSQL.
3. JSONB operators: `->`, `->>`, `@>`, and `?`.
4. GIN index and query performance.
5. Comparison between PostgreSQL with JSONB and MongoDB.

## Part B — Practical Implementation

A database named `jsonb_assignment2` was created with a `products` table containing:
- `id` — Primary key
- `name` — Product name
- `price` — Product price
- `attributes` — JSONB column for flexible product details

### Practical Tasks
1. Created the database and products table.
2. Inserted sample product records.
3. Retrieved records using SELECT.
4. Practised JSONB operators:
   - `->` — Extract JSONB value.
   - `->>` — Extract text value.
   - `@>` — Check JSONB containment.
   - `?` — Check top-level key existence.
5. Created a GIN index on the JSONB column.
6. Used `EXPLAIN ANALYZE` to inspect query execution.
7. Executed queries using regular relational columns.

## Technologies Used
- PostgreSQL 18
- SQL
- JSONB
- GIN Index
- pgAdmin / PostgreSQL Command Line (`psql`)

## Conclusion
This assignment provided practical experience with PostgreSQL's JSONB functionality. It demonstrated how structured relational data and flexible JSONB attributes can be stored and queried within the same database. It also helped in understanding JSONB operators, indexing and query performance.
