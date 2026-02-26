# Module 07 — Security, Compliance & Audit

## Security Prompting Discipline

Before prompting on security topics, observe this rule:
**Do not paste production credentials, real PII, or actual security config into an LLM.**

Use placeholders. The LLM does not need real values to generate correct SQL, DDL, or policy text.

---

## Role-Based Access Control

### PostgreSQL RBAC Design

```
>>> You are a PostgreSQL security architect.

Design a RBAC model for a healthcare application on PostgreSQL 15.
The application accesses a database with these user classes:

- app_service: application service account — needs read/write on specific tables, no DDL
- reporting_ro: reporting tool — SELECT only, no DML, specific schemas
- dba_admin: DBA team — full access except pg_shadow / credential tables
- auditor: read-only access to audit tables only, no access to PII columns

Requirements:
- Follow principle of least privilege
- Use role inheritance (not direct grants to users)
- application user must use a schema other than public
- Revoke public schema defaults

Output:
1. Role hierarchy diagram (text)
2. Full GRANT/REVOKE DDL
3. How to verify the grants (information_schema queries)
4. Common mistakes in PostgreSQL RBAC and how this design avoids them
```

### Oracle Privilege Audit

```
>>> You are an Oracle security auditor.

Write queries to produce a privilege audit report for an Oracle 19c database.

Report must include:
1. All users with DBA role (direct or through role chains)
2. Users with SYSDBA / SYSOPER privileges
3. Object grants: who can SELECT/INSERT/UPDATE/DELETE on tables in schema [SCHEMA_NAME]
4. System privileges granted directly to users (not through roles)
5. Users with no password expiry (PROFILE check)

Format each section as a query that returns: grantee, privilege, admin_option, grant_path
```

### MySQL User Audit

```
>>> You are a MySQL 8 security reviewer.

Write SQL to audit all user privileges in MySQL 8.0.
I need to find:
1. Users with SUPER or GRANT OPTION
2. Users with global privileges (*.* grants)
3. Service accounts that have not logged in for 90 days
4. Accounts with no password or empty password
5. Users whose host is '%' (all hosts — high risk)

For each finding, classify risk: HIGH / MEDIUM / LOW with a one-line explanation.
```

---

## PII Detection & Data Masking

### Column PII Assessment

```
>>> You are a data privacy engineer reviewing a PostgreSQL schema for PII.

Analyze this DDL and classify each column by PII sensitivity under GDPR/HIPAA:
- RED: direct identifier (name, email, SSN, DOB, phone, address)
- YELLOW: quasi-identifier (zip code, gender, age range, IP address)
- GREEN: non-PII (product ID, transaction amount, status codes)

For RED columns: recommend the masking or encryption strategy.
For audit tables containing RED columns: note the retention risk.

Schema: [paste DDL]
Compliance framework: [GDPR / HIPAA / PCI-DSS — choose one or specify both]
```

### Dynamic Data Masking (PostgreSQL)

```
>>> Design a dynamic data masking solution for PostgreSQL 15.

The requirement: the reporting_ro role must see masked versions of these columns:
- customers.email → masked as "j***@***.com"
- customers.phone → masked as "***-***-1234" (last 4 digits visible)
- customers.ssn → fully masked as "***-**-****"

Options to consider:
1. Views with CASE expressions
2. Row Security Policy (RLS) approach
3. Column-level privileges + views

Provide the implementation for option [1 or 2 — your recommendation], with:
- Complete DDL
- How the masking function handles NULLs
- How to verify the masking works as intended
- Performance impact of this approach
```

---

## Encryption

### Encryption at Rest / In Transit Audit

```
>>> You are a PostgreSQL security architect.

Answer these questions for PostgreSQL 15 on Linux:

1. What does PostgreSQL provide natively for encryption at rest?
   What does it NOT provide (and what fills the gap)?
2. How do I verify that connections are using TLS? (SSL status queries)
3. How do I enforce TLS for all connections (reject unencrypted)?
4. For column-level encryption using pgcrypto:
   - Which functions for symmetric encryption?
   - Key management responsibilities (what PG does NOT do)?
   - Performance cost per encrypted column read?
5. What is Transparent Data Encryption (TDE) in PostgreSQL context?
   Which distributions/forks support it?
```

### Encrypting Sensitive Columns with pgcrypto

```
>>> Write a PostgreSQL implementation for encrypting the SSN column
using pgcrypto. The key is stored in an application environment variable
(not in the database).

Requirements:
- Existing data must be migrated to encrypted form
- Application reads must decrypt transparently via a function or view
- Search on encrypted SSN must be possible (exact match only, no range)
- Audit: log every decryption event

Provide:
1. pgcrypto encrypt/decrypt function wrappers
2. Migration script to encrypt existing SSN values
3. The view that decrypts for authorized roles
4. The audit trigger on decryption
5. Risks: what this approach does NOT protect against
```

---

## Compliance & Audit Logging

### Audit Trail Design

```
>>> You are a compliance architect. Design a database audit log for a PCI-DSS
environment in PostgreSQL 15.

PCI DSS 4.0 requirement 10 requires:
- Log all user access to cardholder data
- Log all admin actions (DDL, privilege changes)
- Log failed access attempts
- Retain logs for 12 months (3 months immediately available)
- Tamper-evident log storage

Design:
1. Audit table schema
2. Trigger approach vs. pgaudit extension — recommend one
3. pgaudit configuration for the required event classes
4. Log retention: partition by month + archival to S3 (pg_partman compatible)
5. Tamper-evidence: how to detect log deletion or modification
6. Query to demonstrate a PCI audit: "show all access to the card_numbers table in January"
```

### Row-Level Security (PostgreSQL)

```
>>> Implement Row-Level Security for a multi-tenant SaaS application on PostgreSQL 15.

Requirement:
- Table: accounts(account_id, tenant_id, data...)
- Each tenant must ONLY see their own rows
- The application sets tenant context via: SET app.current_tenant_id = '123'
- Bypass: DBA admin role bypasses RLS for maintenance
- Performance: the RLS predicate must be indexable

Provide:
1. The RLS POLICY DDL
2. How to set the tenant context (SET / current_setting())
3. The index that supports the RLS predicate
4. How to verify RLS is active (pg_policies)
5. How to test that RLS blocks cross-tenant access
6. Potential bypass risks (SECURITY DEFINER functions)
```

---

## Security Hardening Checklist Prompt

```
>>> You are a PostgreSQL 15 security hardening specialist.

Generate a security hardening checklist for a new PostgreSQL 15 instance
going into production for a fintech application.

Categories:
1. Authentication (pg_hba.conf — what methods to allow/deny)
2. Network (listen_addresses, SSL, firewall rules)
3. Users and roles (superuser count, default passwords, public schema)
4. Logging (what to log for security monitoring)
5. Extensions (which extensions introduce risk)
6. Backup security (encryption, access control on backup files)
7. Configuration parameters with security implications

For each item: state the default behavior, the secure configuration,
and the SQL or config change to implement it.
```
