# Module 01 — Foundations of Prompt Engineering

## The DBA Mental Model for LLMs

An LLM is not a database. It does not store facts reliably. Think of it as a **very well-read consultant** who:
- Has read most of the internet, all major documentation, and thousands of Stack Overflow threads
- Has no memory of your specific environment
- Will confidently fill gaps with plausible-sounding fiction
- Gets dramatically better when you give it context

Your job is to provide context the way you provide bind variables — precisely, completely, and with explicit types.

---

## The Anatomy of a High-Quality Prompt

Every effective prompt for database work contains some or all of these layers:

```
[ROLE]         Who is this LLM acting as?
[CONTEXT]      What environment, version, schema, constraints exist?
[TASK]         What exactly do you want done?
[FORMAT]       What should the output look like?
[CONSTRAINTS]  What must NOT appear in the output?
[EXAMPLES]     Optional: show one correct input/output pair
```

### Weak prompt (what most people write)
```
>>> Optimize this query.
SELECT * FROM orders WHERE customer_id = 12345;
```

### Strong prompt (what a senior DBA writes)
```
>>> You are a PostgreSQL 15 query optimizer.

Context:
- Table: orders, ~50M rows, partitioned by order_date (monthly range)
- customer_id has a B-tree index (idx_orders_customer_id)
- Query runs in a reporting context, not OLTP — latency up to 5s acceptable
- Server: 32 vCPUs, 128GB RAM, pg_stat_statements enabled

Task:
Analyze this query and suggest optimizations. Explain the expected query plan
change for each suggestion. Do not suggest bitmap index scans — storage budget
is constrained.

Query:
SELECT * FROM orders WHERE customer_id = 12345;

Format: numbered list of suggestions, each with: change, reason, expected impact.
```

The second prompt gives the LLM everything it needs to give you an expert answer.

---

## Core Techniques

### 1. Role Assignment
Assigning a role shifts the LLM's vocabulary and reasoning frame.

| Role Prompt | Effect |
|-------------|--------|
| "You are a senior Oracle DBA" | Uses Oracle-specific syntax, AWR terminology |
| "You are a PostgreSQL performance engineer" | Focuses on pg_stat_statements, autovacuum, EXPLAIN ANALYZE |
| "You are a MySQL 8 replication specialist" | Brings in GTID, binlog, Group Replication knowledge |
| "You are a database security auditor" | Shifts focus to RBAC, encryption, audit logs |

### 2. Context Injection
Paste schema, EXPLAIN output, or error logs directly. The LLM cannot infer what it cannot see.

```
>>> [schema pasted here]
>>> [EXPLAIN ANALYZE output pasted here]
Given the above, identify any missing indexes for this query pattern: [query]
```

### 3. Constraints
Tell the LLM what NOT to do. This is underused.

```
- Do not use deprecated Oracle syntax
- Output must be compatible with PostgreSQL 13 (no features added after 13)
- Do not suggest solutions that require downtime
- Return only the SQL, no explanatory text
```

### 4. Output Format Specification
Specify format to get usable output.

```
Return as:
1. SQL block (ready to execute)
2. Explanation (max 3 sentences)
3. Risk: LOW / MEDIUM / HIGH with one-line reason
```

### 5. Step-by-Step Reasoning (Chain of Thought)
For complex analysis, ask the LLM to reason before answering.

```
>>> Before answering, reason through:
1. What is the current execution path?
2. What bottleneck does that create?
3. What change addresses it?
Then give your final recommendation.
```

---

## The Trust Hierarchy

Apply the same trust levels you use with junior staff output:

| Output Type | Trust Level | Required Action |
|-------------|-------------|-----------------|
| DDL (CREATE TABLE, ALTER) | Low | Review every line, test in dev |
| DML (UPDATE, DELETE) | Very Low | Never run unreviewed in prod |
| SELECT queries | Medium | Verify logic and index usage |
| Explain plan interpretations | Medium-High | Cross-check with actual EXPLAIN |
| Conceptual explanations | High | Spot-check against docs |
| Version-specific feature flags | Low | Always verify against official docs |

---

## Common Failure Modes

| Failure | Cause | Prevention |
|---------|-------|------------|
| Wrong version syntax | LLM picks older/newer syntax | Always specify version |
| Hallucinated function names | LLM fills gaps with plausible names | Verify all function calls exist |
| Missing index hints for Oracle | LLM defaults to PostgreSQL idioms | Specify the database in role |
| Overly complex rewrites | LLM optimizes for cleverness | Add constraint: "keep it maintainable" |
| Ignoring partitioning | LLM doesn't know your partition scheme | Include partition definition in context |

---

## Iteration Protocol

Prompting is a loop, not a one-shot operation:

```
1. Write initial prompt with role + context + task
2. Evaluate output: is it directionally correct?
3. If wrong: identify what context was missing → add it
4. If incomplete: ask for the next step explicitly
5. If too verbose: add "be concise" or specify max lines
6. If too generic: add a specific constraint or example
```

A good DBA refines a query through EXPLAIN cycles. A good prompter refines through feedback cycles. The skill is the same.
