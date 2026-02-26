# Module 06 — Migrations & Change Management

## Migration Complexity Levels

| Level | Example | LLM Role |
|-------|---------|----------|
| Low | Adding a column with a default | Generate DDL, review locking |
| Medium | PostgreSQL minor version upgrade | Generate checklist, flag breaking changes |
| High | Oracle 12c → PostgreSQL 15 | Assessment, mapping, gap analysis |
| Critical | Schema refactor with zero downtime | Strategy design, step-by-step sequencing |

LLM value increases as complexity increases — there is more pattern knowledge to draw on, and more boilerplate to generate.

---

## Oracle to PostgreSQL Migration

### Step 1: Compatibility Assessment

```
>>> You are an Oracle-to-PostgreSQL migration architect.

I will paste Oracle DDL (tables, sequences, indexes, constraints) and a sample
of the top 20 queries by execution count.

For each Oracle object, classify:
- GREEN: direct PostgreSQL equivalent exists
- YELLOW: workaround required, logic preserved
- RED: no equivalent, redesign needed

For queries: flag any Oracle-specific syntax that will not run on PostgreSQL.

Oracle DDL: [paste]
Top queries: [paste]
Oracle version: [e.g., 12.2.0.1]
Target: PostgreSQL 15 on AWS RDS
```

### Step 2: DDL Conversion

```
>>> Convert this Oracle DDL to PostgreSQL 15.

Rules:
- Preserve all constraint names
- Map data types using this table:
  NUMBER(p,s) → NUMERIC(p,s)
  NUMBER → BIGINT if integer, else NUMERIC
  VARCHAR2 → VARCHAR
  DATE → TIMESTAMP (Oracle DATE includes time — DO NOT map to DATE)
  CLOB → TEXT
  BLOB → BYTEA
- Convert sequences to IDENTITY columns (PostgreSQL 10+ syntax)
- Convert Oracle-style CHECK constraints exactly
- Flag any ROWID references — these have no equivalent

Oracle DDL: [paste]
```

### Step 3: Stored Procedure / PL/SQL Conversion

```
>>> You are a PL/pgSQL conversion expert.

Convert this Oracle PL/SQL procedure to PL/pgSQL (PostgreSQL 15).

Rules:
- Preserve all logic exactly — do NOT optimize or refactor
- Flag any Oracle package references (no direct PG equivalent)
- Map exception names:
  NO_DATA_FOUND → NOT FOUND (use GET DIAGNOSTICS or check ROW_COUNT)
  TOO_MANY_ROWS → raise your own exception
  DUP_VAL_ON_INDEX → catch unique_violation (SQLSTATE 23505)
- DBMS_OUTPUT.PUT_LINE → RAISE NOTICE
- Autonomous transactions: NOT available in PG — flag each usage
- Note any PRAGMA that has no PG equivalent

PL/SQL: [paste]
```

### Step 4: Data Migration Script

```
>>> You are a data migration engineer.

Write a PostgreSQL migration script (using psql or pg_dump compatible format)
to migrate data from these Oracle tables to PostgreSQL.

Approach: Use COPY command for performance.
Handle:
- DATE → TIMESTAMP conversion
- NUMBER → NUMERIC precision
- NULL handling
- CLOB → TEXT (assume UTF-8)

Source Oracle tables: [list with row counts]
Target PostgreSQL schema: [paste]
Migration window: [e.g., 4 hour maintenance window]

Output:
1. Pre-migration validation queries (row counts, checksum)
2. Migration script structure
3. Post-migration validation queries
4. Rollback plan
```

---

## Zero-Downtime Schema Changes

### Adding a Column

```
>>> I need to add a column to a PostgreSQL 15 table with 300M rows.
The table receives 2000 writes/second. Downtime is not acceptable.

Column to add: status VARCHAR(20) NOT NULL DEFAULT 'active'

Provide:
1. Why a simple ALTER TABLE ADD COLUMN would or would not lock the table
2. The safe approach using a volatile default or backfill strategy
3. Step-by-step DDL with the timing for each step
4. How to verify no queries are broken during the migration
```

### Renaming a Column (Zero Downtime)

```
>>> I need to rename column "user_name" to "username" in PostgreSQL 15.
The table has 50M rows and there are 15 application services reading this column.
Downtime is not an option.

Describe the expand-contract pattern for this rename:
1. Expand phase: make both names work
2. Migrate phase: update application code
3. Contract phase: remove old name

Provide exact DDL and the trigger/generated column approach for the expand phase.
```

### Index Creation Without Locking

```
>>> Write the safest way to create this index on a live PostgreSQL 15 table
with 200M rows and 24/7 writes.

Index needed: CREATE INDEX idx_orders_customer_status ON orders(customer_id, status)

Include:
1. The CONCURRENTLY option and its implications
2. How to monitor progress (pg_stat_progress_create_index)
3. What happens if it fails partway
4. How to verify it is being used after creation
```

---

## Version Upgrade Prompts

### PostgreSQL Major Version Upgrade

```
>>> I am upgrading PostgreSQL from version 14 to 16 using pg_upgrade.

Server: AWS RDS (or: self-managed Linux)
Replication: streaming replica exists
Extensions in use: [list, e.g., pg_stat_statements, PostGIS, pgcrypto]

Provide:
1. Pre-upgrade checklist (incompatibilities, deprecated features between 14 and 16)
2. pg_upgrade command with appropriate flags
3. How to handle the replica during upgrade
4. Post-upgrade steps (analyze, reindex, extension updates)
5. Rollback procedure if upgrade fails

Flag any behavior changes between PG14 and PG16 that could break existing queries.
```

### MySQL 5.7 to 8.0 Upgrade

```
>>> I am planning a MySQL 5.7 to 8.0 upgrade on a production server.
The application uses [list key features: GROUP BY, ONLY_FULL_GROUP_BY, etc.]

Provide:
1. Breaking changes between 5.7 and 8.0 that could affect queries
   (especially GROUP BY behavior, default charset, caching changes)
2. Pre-upgrade validation SQL to find incompatible queries
3. The upgrade path (in-place vs. dump-restore)
4. Post-upgrade parameter review (removed params in 8.0)
5. How to run mysqlcheck and what to do with errors
```

---

## ETL & Data Pipeline Prompts

### Generate a Staging Load Pattern

```
>>> You are a PostgreSQL ETL architect.

Design a staging-table load pattern for ingesting 10M rows/day from a flat file
into a PostgreSQL 15 fact table. Use COPY for performance.

Requirements:
- Idempotent: re-running the load must not duplicate data
- The target table has a unique constraint on (source_id, event_date)
- On conflict: update the row (upsert)
- Must track: load timestamp, source file name, row count, error count
- Partial load recovery: if load fails, it must be re-runnable

Output:
1. Staging table DDL
2. COPY command for the staging table
3. UPSERT SQL from staging to target (INSERT ... ON CONFLICT)
4. Load audit table DDL and INSERT
5. Error handling approach for malformed rows
```

### CDC Migration Cutover

```
>>> I am migrating a live Oracle 19c OLTP database to PostgreSQL 15
using Change Data Capture (CDC) via [AWS DMS / Debezium / GoldenGate].

The cutover plan involves:
1. Initial load completed (snapshot)
2. CDC running — lag is currently under 30 seconds
3. Need to cut over application with minimal downtime

Design the cutover sequence:
1. Steps to drain the CDC queue fully
2. How to verify data consistency at cutover (row count + checksum approach)
3. The switch-over sequence for the application connection string
4. How long to keep the Oracle source available for rollback
5. What to do if data inconsistency is detected post-cutover
```
