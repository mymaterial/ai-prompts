# Module 02 — SQL Query Crafting & Optimization

## When to Use LLMs for SQL

**Use it for:**
- First drafts of complex analytical queries
- Translating business requirements to SQL
- Translating queries between dialects (Oracle → PostgreSQL)
- Writing boilerplate (pagination, CTEs, window functions)

**Don't use it for:**
- Production DML without review
- Queries against schemas the LLM has never seen (inject the schema)
- Queries where correctness is safety-critical

---

## Prompt Patterns

### Pattern 1: Query from Business Requirement

```
>>> You are a PostgreSQL 15 developer DBA.

Schema:
CREATE TABLE orders (
    order_id    BIGSERIAL PRIMARY KEY,
    customer_id INT NOT NULL,
    status      VARCHAR(20) NOT NULL,  -- 'pending','shipped','delivered','cancelled'
    order_date  DATE NOT NULL,
    total_amt   NUMERIC(12,2)
);
CREATE TABLE order_items (
    item_id     BIGSERIAL PRIMARY KEY,
    order_id    BIGINT REFERENCES orders(order_id),
    product_id  INT NOT NULL,
    qty         INT NOT NULL,
    unit_price  NUMERIC(10,2)
);

Requirement:
"Show me the top 10 customers by revenue in the last 90 days,
excluding cancelled orders, with their order count and average order value."

Return:
1. The SQL query (use CTEs for clarity)
2. The indexes this query would benefit from
3. Risk: any implicit type cast or potential null issue
```

### Pattern 2: Explain an Existing Query

```
>>> You are an expert in PostgreSQL query internals.

Explain what this query does in plain English, step by step.
Then identify any performance concerns.

Query:
WITH ranked AS (
    SELECT
        customer_id,
        order_id,
        total_amt,
        ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
    FROM orders
    WHERE status != 'cancelled'
)
SELECT customer_id, order_id, total_amt
FROM ranked
WHERE rn = 1;

Context: orders table has 80M rows. customer_id is not indexed.
```

### Pattern 3: Query Dialect Translation

```
>>> Translate this Oracle query to PostgreSQL 15 syntax exactly.
Preserve all logic. Flag any Oracle-specific behavior that has no direct
PostgreSQL equivalent — do not silently substitute.

Oracle query:
SELECT
    e.employee_id,
    e.last_name,
    LISTAGG(d.department_name, ', ') WITHIN GROUP (ORDER BY d.department_name) AS depts
FROM employees e
JOIN employee_departments ed ON e.employee_id = ed.employee_id
JOIN departments d ON ed.department_id = d.department_id
GROUP BY e.employee_id, e.last_name;
```

**What to watch for in translation:**
- `ROWNUM` → `LIMIT` or `ROW_NUMBER()`
- `NVL()` → `COALESCE()`
- `DECODE()` → `CASE WHEN`
- `CONNECT BY` → recursive CTEs
- `MINUS` → `EXCEPT`
- Oracle date arithmetic → PostgreSQL interval syntax
- Sequences: `seq.NEXTVAL` → `nextval('seq')`

### Pattern 4: Window Function Construction

```
>>> You are a SQL analyst. Write a PostgreSQL query using window functions to:
- For each product, show its monthly revenue
- Show the 3-month rolling average revenue
- Show the month-over-month growth percentage
- Flag if growth is negative

Schema:
sales(sale_id, product_id, sale_date DATE, revenue NUMERIC)

Use CTEs. Add comments explaining each window frame.
```

### Pattern 5: Query Performance Analysis from EXPLAIN ANALYZE

```
>>> You are a PostgreSQL performance engineer.

Analyze this EXPLAIN ANALYZE output. Identify the top 2 bottlenecks.
For each bottleneck: state what it is, why it is slow, and what change would fix it.
Do not suggest changes that require table rewrites if row count exceeds 100M.

EXPLAIN ANALYZE output:
[paste your EXPLAIN ANALYZE output here]

Table sizes:
- orders: 120M rows
- customers: 2M rows

Existing indexes:
- orders: idx_orders_status (status), idx_orders_date (order_date)
- customers: PRIMARY KEY (customer_id)
```

---

## Advanced: Iterative Query Refinement

Use a multi-turn approach for complex queries:

**Turn 1 — Get the structure right:**
```
>>> Write the skeleton of a query that calculates customer lifetime value
segmented by acquisition channel. Use CTEs. Use placeholder comments
where you need my schema details.
```

**Turn 2 — Fill in schema:**
```
>>> Here is my actual schema. Replace your placeholders with the real columns.
[paste schema]
```

**Turn 3 — Optimize:**
```
>>> The query works but runs in 45 seconds on 90M rows.
Here is the EXPLAIN ANALYZE output: [paste]
What are the top 3 changes to bring this under 5 seconds?
```

---

## Query Review Prompt (Code Review Use Case)

```
>>> You are a senior DBA doing a code review. Review this query for:
1. Correctness: will it return the right result set?
2. Performance: any obvious bottlenecks or missing indexes?
3. Safety: any implicit conversions, null risks, or locking concerns?
4. Style: does it follow readable SQL conventions?

Score each category: PASS / WARN / FAIL with a one-line reason.

Query: [paste query]
Schema: [paste relevant tables]
Database: PostgreSQL 15, table sizes: [include sizes]
```

---

## MySQL-Specific Prompts

```
>>> You are a MySQL 8.0 expert.

This query is running slow on a table with 30M rows and InnoDB engine.
The server uses RDS MySQL 8.0.28.

Analyze and suggest optimizations. Consider:
- InnoDB buffer pool behavior
- MySQL optimizer hints if needed
- Whether a covering index would help

Query: [paste]
EXPLAIN output: [paste]
Existing indexes: [list]
```

---

## Oracle-Specific Prompts

```
>>> You are an Oracle 19c performance expert.

I have an AWR report showing this SQL_ID is the top CPU consumer.
The query uses a hash join between a 500M row fact table and a 10K row
dimension. Statistics were last gathered 30 days ago.

Suggest:
1. Whether to use a hint or fix statistics
2. The specific hint syntax if applicable
3. Whether a materialized view would help long-term

SQL: [paste]
AWR excerpt: [paste relevant section]
```
