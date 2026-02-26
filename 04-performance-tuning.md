# Module 04 — Performance Tuning Prompts

## DBA Mindset for LLM-Assisted Tuning

Performance tuning is interpretive. The LLM cannot run EXPLAIN, it cannot read your AWR interactively, and it does not know your data distribution. What it can do:
- Interpret EXPLAIN output you paste in
- Suggest hypotheses from wait event patterns
- Generate the ALTER / CREATE INDEX / config change once you validate the hypothesis
- Draft the runbook for applying the fix

Always separate **diagnosis** (which you own) from **generation** (where LLMs help).

---

## PostgreSQL Performance Prompts

### P1: EXPLAIN ANALYZE Interpretation

```
>>> You are a PostgreSQL query plan expert.

Analyze this EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) output.

Provide:
1. Dominant cost node (where the query spends most time)
2. Whether row estimates are accurate (compare estimated vs actual rows)
3. The single highest-impact change I can make
4. The SQL or DDL to implement that change

Context:
- PostgreSQL 15.4
- Table: transactions, 450M rows, partitioned by month
- Shared buffers: 32GB, effective_cache_size: 96GB
- This query runs 500 times/minute in OLTP context
- Acceptable latency: <100ms

EXPLAIN output:
[paste full EXPLAIN ANALYZE output]
```

### P2: Index Candidate Analysis

```
>>> You are a PostgreSQL DBA. I will give you a slow query and the table DDL.
Recommend indexes. For each recommended index:

1. Write the exact CREATE INDEX statement (use CONCURRENTLY)
2. Explain which part of the query plan it improves
3. Estimate write overhead (INSERT/UPDATE impact)
4. State whether it is a covering index and why

Do not recommend more than 3 indexes. Prioritize by impact.

Query: [paste]
Table DDL: [paste]
Current indexes: [paste \d output or CREATE INDEX statements]
Query frequency: [X per second]
Read:write ratio: [e.g., 80:20]
```

### P3: autovacuum Diagnosis

```
>>> You are a PostgreSQL autovacuum specialist.

I suspect autovacuum is not keeping up with bloat on a high-write table.

Given this pg_stat_user_tables output and pg_class data, diagnose:
1. Is autovacuum falling behind? Why?
2. What dead tuple accumulation is expected given the write rate?
3. Recommend specific autovacuum parameter changes (per-table preferred)
4. Should I run a manual VACUUM ANALYZE? If so, what parameters?

Data:
pg_stat_user_tables output: [paste]
Table: orders_2024 — 80M rows, ~2000 UPDATEs/second
Current autovacuum_vacuum_scale_factor: 0.2 (default)
Last autovacuum: [timestamp from pg_stat_user_tables]
n_dead_tup: [value]
```

### P4: Configuration Tuning

```
>>> You are a PostgreSQL DBA tuning postgresql.conf for this workload.

Server: 64 vCPU, 256GB RAM, NVMe SSD (local, not networked)
Workload: OLTP — 80% reads, 20% writes, ~5000 TPS
PostgreSQL version: 15
Current bottleneck: high CPU on sort operations and sequential scans

Review and suggest values for these parameters. For each:
state the current default, your recommended value, and the reason.

Parameters:
- shared_buffers
- effective_cache_size
- work_mem
- maintenance_work_mem
- wal_buffers
- checkpoint_completion_target
- random_page_cost
- effective_io_concurrency
- max_parallel_workers_per_gather
- autovacuum_vacuum_cost_delay
```

---

## Oracle Performance Prompts

### O1: AWR Report Analysis

```
>>> You are an Oracle 19c DBA with deep AWR analysis expertise.

I will paste the Top 5 Timed Events and Top SQL sections from an AWR report.
Diagnose:
1. What is the primary bottleneck? (CPU, I/O, lock waits, parse overhead?)
2. Which SQL_ID(s) are highest priority?
3. What is your first recommended action?

Constraints:
- RAC environment, 4 nodes
- Cannot take the database offline
- Application team cannot change code without a 2-week lead time

AWR excerpt:
[paste Top 5 Timed Events]
[paste Top SQL by Elapsed Time]
```

### O2: Execution Plan Analysis

```
>>> You are an Oracle performance engineer.

Analyze this execution plan from DBMS_XPLAN.DISPLAY_CURSOR.
Focus on:
1. Cardinality misestimates (E-Rows vs A-Rows)
2. Which operation has the highest elapsed time contribution
3. Whether the optimizer chose the correct join method
4. Whether a hint is warranted or if stats should be fixed

Plan: [paste DBMS_XPLAN output]
Table stats last gathered: [date]
Table row counts: [list]
Bind variable values (if known): [list]
```

### O3: Index vs Partition Elimination

```
>>> You are an Oracle partitioning expert.

The query below scans a 1B-row table partitioned by range on sale_date.
The EXPLAIN PLAN shows partition pruning is occurring but it still does
a full partition scan within each selected partition.

Determine:
1. Why local indexes are (or are not) being used
2. Whether a composite partition (range-hash or range-list) would help
3. The exact DDL change and its risks

Query: [paste]
Table DDL with partition clause: [paste]
EXPLAIN PLAN output: [paste]
```

---

## MySQL Performance Prompts

### M1: Slow Query Log Analysis

```
>>> You are a MySQL 8.0 performance engineer.

Analyze this slow query log entry. The server is RDS MySQL 8.0.28, InnoDB.

Provide:
1. Why is this query slow? (index miss, sort, join order?)
2. EXPLAIN output interpretation (I'll provide it below)
3. Recommended index — write the exact ALTER TABLE ADD INDEX statement
4. Whether optimizer hints would help, and if so, the exact syntax

Slow query log entry: [paste]
EXPLAIN output: [paste]
Table row counts: [list]
Existing indexes (SHOW INDEX FROM output): [paste]
```

### M2: Replication Lag Diagnosis

```
>>> You are a MySQL 8 replication specialist.

Replication lag on a replica has grown to 3 hours and is increasing.
This is a single-source, single-replica setup using GTID-based replication
with binlog_format=ROW.

Given this SHOW SLAVE STATUS output, diagnose the lag cause and recommend:
1. Immediate mitigation (without restarting replication)
2. Whether parallel replication would help — current slave_parallel_workers=1
3. Long-term architectural change if this is structural

SHOW SLAVE STATUS output: [paste relevant fields]
Replica server specs: 8 vCPU, 32GB RAM, HDD (not SSD)
Primary write rate: ~3000 row-level changes/second
```

---

## Cross-Database: Wait Event Mapping

Use this prompt when moving between databases:

```
>>> I am a DBA experienced in Oracle who is now diagnosing a PostgreSQL
performance problem. Map these Oracle wait events to their PostgreSQL
equivalents from pg_stat_activity and pg_wait_sampling:

Oracle waits I understand:
- db file sequential read
- log file sync
- enq: TX - row lock contention
- latch: shared pool
- cursor: pin S wait on X

For each: what is the PostgreSQL equivalent, where do I find it,
and what does it indicate?
```
