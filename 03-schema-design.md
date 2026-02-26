# Module 03 — Schema Design & DDL

## The LLM's Strength in Schema Work

Schema design is where LLMs are safest for DBAs: the output is DDL, which is:
- Human-readable before execution
- Testable in a dev/test environment
- Usually idempotent when written carefully

The LLM brings breadth — patterns from thousands of schemas. You bring depth — your specific access patterns, cardinality, and growth trajectory.

---

## Pattern 1: Schema Design from Requirements

```
>>> You are a PostgreSQL 15 database architect.

Design a schema for the following system. Apply 3NF normalization.
Include constraints, foreign keys, and appropriate data types.

System: Multi-tenant SaaS application for invoice management.
Requirements:
- Multiple organizations (tenants), each isolated
- Organizations have users with roles (admin, billing, viewer)
- Invoices belong to an organization, have line items, status history
- Line items reference a product catalog (global, not per-tenant)
- Need to track who changed invoice status and when
- Expected scale: 500 tenants, 10K invoices/tenant over 5 years

Constraints:
- PostgreSQL 15
- Must support row-level security per tenant
- Do NOT use EAV (entity-attribute-value) pattern
- Include created_at, updated_at on all tables

Output:
1. Table list with brief purpose
2. Full DDL with comments
3. Indexes (not just primary keys)
4. 3 potential design problems with this schema at scale
```

### Evaluating Schema Output

After getting DDL, follow up:

```
>>> Review this schema you just generated against these access patterns:
1. List all unpaid invoices for a tenant (runs every page load)
2. Monthly revenue report across all tenants (runs nightly)
3. Audit log: who changed invoice #12345 and when (ad-hoc)

For each pattern: state whether the schema supports it efficiently,
and what index or structural change would improve it.
```

---

## Pattern 2: Normalization Analysis

```
>>> You are a database normalization expert.

Analyze this table for normalization violations (1NF through BCNF).
For each violation: identify the normal form it breaks, explain the anomaly
it causes, and provide the corrected table structure.

Table:
CREATE TABLE employee_projects (
    emp_id          INT,
    emp_name        VARCHAR(100),
    emp_department  VARCHAR(50),
    dept_manager    VARCHAR(100),
    project_id      INT,
    project_name    VARCHAR(100),
    project_lead    VARCHAR(100),
    hours_allocated DECIMAL(5,2),
    PRIMARY KEY (emp_id, project_id)
);
```

---

## Pattern 3: Partitioning Strategy

```
>>> You are a PostgreSQL partitioning expert.

Recommend a partitioning strategy for this table.

Table: audit_log
Expected row count: 2B rows over 3 years
Insert rate: ~500K rows/day
Query patterns:
  - 90% of queries filter on event_date (last 30/60/90 days)
  - 10% filter on user_id + event_date range
  - Retention: delete data older than 2 years
  - Reports aggregate by month

Current DDL:
CREATE TABLE audit_log (
    log_id      BIGSERIAL PRIMARY KEY,
    user_id     INT NOT NULL,
    event_type  VARCHAR(50),
    event_date  TIMESTAMPTZ NOT NULL,
    payload     JSONB
);

Provide:
1. Recommended partition type and key
2. Full DDL with partitions
3. Index strategy per partition
4. Partition maintenance script (monthly rotation)
5. Trade-offs vs. not partitioning
```

---

## Pattern 4: Index Design

```
>>> You are a PostgreSQL index design specialist.

Given these query patterns and schema, recommend a complete index strategy.
For each index: provide the CREATE INDEX statement, the query it serves,
and whether it is a covering index.

Schema: [paste relevant tables]

Query patterns (with frequency):
1. [query] — runs 10K times/hour
2. [query] — runs 100 times/hour
3. [query] — runs once/day (report)

Constraints:
- Write-heavy table (~5K inserts/minute)
- Storage budget: max 20% overhead on base table size
- PostgreSQL 15, standard B-tree unless you justify otherwise
```

---

## Pattern 5: Oracle to PostgreSQL Schema Migration Assessment

```
>>> You are a database migration architect with expertise in Oracle-to-PostgreSQL migrations.

Review this Oracle DDL and produce:
1. PostgreSQL-equivalent DDL
2. A compatibility table: for each Oracle feature used, state whether PostgreSQL
   has a direct equivalent, a workaround, or no equivalent
3. Data type mapping with any precision/scale differences
4. Any Oracle-specific constraints (ENABLE VALIDATE, etc.) and how to handle them

Oracle DDL:
[paste Oracle CREATE TABLE statements, sequences, constraints]

Target: PostgreSQL 15 on AWS RDS.
```

**Common Oracle→PostgreSQL type mapping cheat sheet to include in prompt context:**

```
Oracle               PostgreSQL
-----------          ----------------
NUMBER(p,s)          NUMERIC(p,s)
NUMBER               NUMERIC or FLOAT8
VARCHAR2(n)          VARCHAR(n)
NVARCHAR2(n)         VARCHAR(n)  -- Unicode already default in PG
DATE                 TIMESTAMP   -- Oracle DATE has time component!
TIMESTAMP WITH TZ    TIMESTAMPTZ
CLOB                 TEXT
BLOB                 BYTEA
RAW(n)               BYTEA
XMLTYPE              XML
```

---

## Pattern 6: Schema Review for a Code Change

```
>>> You are a DBA reviewer.

A developer is adding this migration to a production PostgreSQL 15 database
with 24/7 uptime requirements. The affected table has 200M rows.

Review this migration DDL for:
1. Locking risks (will it block reads or writes, and for how long?)
2. Correctness (syntax errors, constraint issues)
3. Reversibility (can this be rolled back cleanly?)
4. Missing steps (any side effects not handled?)

Suggest the safest execution approach given the table size.

Migration DDL:
[paste ALTER TABLE or migration script]
```

---

## Schema Anti-Pattern Detection

Use this as a schema health check:

```
>>> Review this schema and identify any of these anti-patterns:
- Overuse of VARCHAR(MAX) or TEXT where bounded length is appropriate
- Missing NOT NULL constraints where data is always required
- Integer surrogate keys where natural keys suffice
- EAV (entity-attribute-value) misuse
- JSON blobs hiding structured data that should be columns
- Missing foreign key constraints
- Timestamp columns without timezone (TIMESTAMP vs TIMESTAMPTZ)
- Sequences that will overflow in expected data volume
- Tables with no indexes beyond the primary key

For each anti-pattern found: quote the column/table, explain the risk,
and suggest the fix.

Schema: [paste full DDL]
```
