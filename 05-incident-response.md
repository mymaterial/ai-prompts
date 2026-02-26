# Module 05 — Incident Response & RCA

## Using LLMs Under Pressure

During an active incident, prompting discipline breaks down. Here is the rule:
**Keep a pre-written prompt template open at all times.** Paste your data in. Do not improvise prompts during a P1.

The LLM's value in an incident:
- Rapid hypothesis generation from symptoms
- Generating the diagnostic SQL you might forget under pressure
- Drafting the comms update (saves cognitive load)
- Structuring the RCA document after the incident

The LLM cannot:
- Access your system
- Know the current state of your cluster
- Replace your judgement on whether to failover

---

## Pre-Built Incident Templates

### Template 1: Database Slowdown — First 5 Minutes

```
>>> You are a senior DBA helping triage a production database slowdown.

Database: [PostgreSQL 15 / Oracle 19c / MySQL 8.0]
Time of onset: [HH:MM UTC]
Impact: [queries taking 10x longer / connection pool exhausted / etc.]

Paste the following (whatever you have):
- Active sessions / long-running queries: [paste]
- Lock wait info: [paste]
- Recent error log lines: [paste]
- Any recent deployments or changes: [describe]

Step 1: Based on these symptoms, list the 5 most likely root causes in priority order.
Step 2: For each cause, give me the diagnostic SQL to confirm or rule it out.
Step 3: For the top 2 causes, what is the immediate mitigation (not the fix)?
```

### Template 2: Connection Pool Exhaustion

```
>>> You are a PostgreSQL DBA. Connection pool is exhausted.
max_connections = [value], current connections = [value from pg_stat_activity]

Paste:
SELECT state, wait_event_type, wait_event, count(*)
FROM pg_stat_activity GROUP BY 1,2,3 ORDER BY 4 DESC;
output: [paste]

Diagnose:
1. What is accumulating connections? (idle, idle in transaction, active long-running?)
2. What is the immediate kill-or-terminate action?
3. What caused this — is it application behavior or DB config?
4. How do I prevent recurrence? (PgBouncer config, connection timeout settings?)

Do not suggest increasing max_connections as a permanent fix.
```

### Template 3: Replication Failure

**PostgreSQL streaming replication:**
```
>>> You are a PostgreSQL streaming replication expert.

The replica has stopped replicating. Primary is healthy.

Primary pg_stat_replication output: [paste]
Replica postgresql.log (last 50 lines): [paste]
pg_wal directory size on primary: [value]
wal_keep_size setting: [value]

Diagnose:
1. Is this a WAL gap (replica fell too far behind)?
2. Is this a network/auth issue?
3. What is the recovery path without data loss?
4. If re-initializing is required, give me the exact pg_basebackup command.
```

**Oracle Data Guard:**
```
>>> You are an Oracle Data Guard expert.

The standby database has a gap in redo log application.

v$dataguard_status output: [paste]
v$archive_gap output: [paste]
Standby alert log (last 100 lines): [paste]

Diagnose:
1. Why did the gap occur?
2. Can it be automatically resolved (FAL mechanism)?
3. If manual intervention is needed, what are the exact steps?
4. How do I verify the standby is current after recovery?
```

### Template 4: Lock Contention / Deadlock

**PostgreSQL:**
```
>>> You are a PostgreSQL lock expert.

We have blocking chains causing query timeouts.

pg_locks joined with pg_stat_activity output: [paste]
OR
Deadlock error from postgresql.log: [paste]

Provide:
1. The blocking query (if identifiable) and its PID
2. The command to safely terminate the blocker: pg_terminate_backend(pid)
3. What transaction pattern caused this? (missing index causing table lock? explicit LOCK?)
4. The code/query change to prevent recurrence
```

**Oracle:**
```
>>> You are an Oracle DBA. We have enq: TX - row lock contention in the AWR.

v$lock output: [paste]
v$session for blocking sessions: [paste]

Identify:
1. Which session is the root blocker (not just in the chain)
2. The transaction it has open
3. Whether to kill the session (ALTER SYSTEM KILL SESSION syntax)
4. What application behavior is causing long-open transactions
```

---

## RCA Document Generation

After the incident is resolved, use this to draft your RCA:

```
>>> You are a technical writer with database expertise. Write a Root Cause Analysis
document for this database incident. Use the 5-Whys structure.

Incident summary:
- Date/time: [UTC timestamps, start to end]
- Database: [system name, type, version]
- Impact: [users affected, revenue impact if known, error rate]
- Detection: [how was it found — alert / user report / monitoring]
- Resolution: [what action fixed it]

Timeline of events: [paste your notes]
Contributing factors: [list what you know]

Output format:
1. Executive Summary (3 sentences max)
2. Timeline (tabular: time | event | action taken | who)
3. Root Cause (5-Whys drill-down)
4. Contributing Factors
5. Resolution Actions Taken
6. Preventive Actions (with owner and due date fields left blank)
7. Detection Gap: why wasn't this caught before impact?
```

---

## Alert Triage Prompts

### Disk Space Alert

```
>>> You are a PostgreSQL DBA. I received a disk space alert.
The database server disk is at 85% usage.

Given this breakdown:
df -h output: [paste]
du -sh /var/lib/postgresql/* output: [paste]
pg_database_size for all databases: [paste]

Identify:
1. The top consumers of disk space
2. Whether any can be safely reclaimed immediately (WAL segments, temp files, dead space)
3. The SQL to find the largest tables and their dead tuple ratio
4. Long-term recommendations
```

### High CPU Alert

```
>>> You are a PostgreSQL DBA. CPU is sustained at 95% for 20 minutes.

pg_stat_activity (active queries only): [paste]
top output or CPU profile: [paste]
Recent query volume changes: [describe or paste pg_stat_statements delta]

Diagnose:
1. Is this query-driven CPU (sort, hash join, sequential scan) or background process (autovacuum, checkpointing)?
2. Which query or process is consuming the most CPU?
3. Immediate action to reduce CPU
4. Whether this is a symptom of a missing index or stat issue
```

---

## On-Call Runbook Generation

```
>>> You are a senior DBA writing runbooks for on-call engineers.

Write a runbook for this alert: "PostgreSQL replica lag > 5 minutes"

The on-call engineer may have 2 years of general Linux experience
but limited PostgreSQL expertise.

Runbook must include:
1. Immediate severity assessment (is this a P1, P2, or P3?)
2. Step-by-step diagnostic commands with expected output description
3. Decision tree: if X then do Y, if Z then escalate
4. Escalation path and contacts (leave placeholders)
5. Resolution steps for the 3 most common causes
6. How to verify resolution
7. Post-incident: what to record in the incident log
```
