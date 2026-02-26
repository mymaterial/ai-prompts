# Module 08 — The DBA Manager Role

## Prompting for Leadership Deliverables

The DBA Manager's time is spent on communication, planning, and decision-making — not DDL. LLMs are powerful here because the output is text (documents, analyses, emails) not code. The risk of hallucination is lower because the output is reviewed by humans with domain knowledge before it reaches an audience.

Key use cases:
- Capacity planning documents
- Vendor evaluation frameworks
- Job description and interview design
- Technical roadmaps
- Incident post-mortems and executive summaries
- Budget justification

---

## Capacity Planning

### Database Growth Projection

```
>>> You are a database capacity planning specialist.

Based on the following metrics, project storage and compute requirements
for the next 18 months. Identify when we will hit critical thresholds.

Current state:
- PostgreSQL cluster: primary + 2 replicas
- Current storage: 4TB used / 8TB provisioned
- Monthly growth rate: 180GB/month (consistent last 6 months)
- CPU average: 45%, peak 78%
- Memory: 64GB, currently 80% utilized (buffer pool fills quickly after restart)
- Connections: peaks at 380 of 500 max_connections

Business drivers:
- New product launch in Q3 expected to add 30% to write volume
- Analytics workload moving to a dedicated replica (reduce primary CPU by ~15%)
- Retention policy change: from 5 years to 7 years effective Q1

Output:
1. Month-by-month storage projection (table)
2. When we hit 80% storage (action threshold)
3. Connection headroom analysis
4. Recommended scaling actions with timing
5. Assumptions clearly stated
```

### Hardware/Cloud Sizing Prompt

```
>>> I am sizing a new PostgreSQL 16 deployment on AWS RDS for this workload.

Workload profile:
- OLTP: 3000 TPS sustained, 8000 TPS peak (2 hours/day)
- Data volume: 2TB initial, 500GB/year growth
- Read replicas: 2 required for reporting
- SLA: 99.95% uptime, RTO 15 minutes, RPO 5 minutes
- Multi-AZ required

Analyze and recommend:
1. Instance class and size (db.r6g vs db.r7g, memory-optimized vs general)
2. Storage type (gp3 vs io2) and IOPS provisioning
3. Multi-AZ vs Aurora PostgreSQL — trade-offs for this workload
4. Read replica sizing
5. Estimated monthly cost range (use current AWS pricing estimates, note pricing may vary)
6. Scaling triggers: when to resize vs. when to re-architect
```

---

## Vendor Evaluation

### Database Technology Evaluation Framework

```
>>> You are a database architect helping evaluate database technologies
for a new greenfield product.

We are choosing between:
Option A: PostgreSQL 16 (self-managed on Kubernetes)
Option B: AWS Aurora PostgreSQL
Option C: Google Cloud Spanner
Option D: CockroachDB

Our requirements:
- Global multi-region active-active writes
- 99.999% SLA
- Relational model (strong consistency required)
- Team has 3 PostgreSQL DBAs, no Spanner or CockroachDB experience
- Budget: moderate (not price-sensitive, but not unlimited)
- Compliance: SOC2 Type II required

Produce an evaluation matrix with these criteria:
- Consistency model
- Availability and failover characteristics
- PostgreSQL compatibility (can we use existing tooling?)
- Operational complexity (who manages it?)
- Talent availability
- Total cost of ownership
- Compliance certifications
- Vendor lock-in risk

Score each option 1-5 on each criterion. Justify each score in one sentence.
End with a recommendation and the top 3 risks of that choice.
```

### Open Source Tool Evaluation

```
>>> Compare these PostgreSQL connection pooling solutions for our environment:

Options: PgBouncer 1.22 vs pgpool-II vs Odyssey

Our environment:
- 200 application threads, each opening connections frequently
- Primarily short OLTP transactions (< 100ms)
- PostgreSQL 15 primary + 2 replicas (need load balancing)
- We currently have zero pooler in place (direct connections)

Evaluate on:
- Transaction vs session mode support
- Load balancing and read/write split capability
- Operational maturity and community support
- Performance overhead
- Configuration complexity
- Known failure modes

Give a clear recommendation for our workload and the top 3 configuration
parameters we should tune after deploying it.
```

---

## Hiring & Team Building

### Job Description Generation

```
>>> Write a job description for a Senior PostgreSQL DBA position.

Company context: fintech startup, 150 employees, $50M ARR, growing to 400 in 2 years.
The database team is currently 1 person (this hire makes it 2).

Role specifics:
- 70% production operations (performance, reliability, on-call)
- 20% architecture and schema review for engineering teams
- 10% automation and tooling

Must-have skills: PostgreSQL 13+, Linux, monitoring (Prometheus/Grafana preferred), SQL performance tuning
Nice-to-have: AWS RDS/Aurora, Python for automation, pgBouncer experience

Include:
- Clear seniority signals (years of experience, problem complexity)
- What makes this role interesting (growth, tech challenges)
- Avoid generic filler ("passionate about technology")
- Include compensation transparency placeholder
- Remote/hybrid/on-site: [your preference]
```

### Interview Question Bank

```
>>> You are a senior DBA writing an interview question bank for a
Senior PostgreSQL DBA role. The interview structure is:

Round 1: Technical screen (45 min) — 5 questions
Round 2: Deep technical (90 min) — 3 scenarios
Round 3: System design (60 min) — 1 design problem

For each question/scenario:
- The question text
- What a good answer covers (evaluator guide)
- Red flags to watch for
- Difficulty level: L4 (mid) / L5 (senior) / L6 (staff)

Focus areas: query optimization, replication, incident handling,
schema design, and PostgreSQL internals (vacuum, WAL, MVCC basics).
```

---

## Technical Roadmap & Strategy

### Database Modernization Roadmap

```
>>> You are a database strategy consultant. Draft a 12-month database
modernization roadmap for this situation:

Current state:
- Oracle 12c (on-prem, 3 databases, 15 years old)
- MySQL 5.7 (on-prem, 2 databases, end of support Oct 2024)
- No monitoring beyond native DB tools
- Manual backup procedures, tested quarterly
- Zero automation, all changes via manual runbooks

Goals:
- Reduce Oracle licensing cost (long-term migration to PostgreSQL)
- MySQL 5.7 → 8.0 urgently (EOL risk)
- Implement observability stack
- Automate DR testing

Constraints:
- 2 DBAs (including me), 1 junior
- Budget for cloud tools: $5K/month approved
- Cannot touch the Oracle CRM database until next fiscal year

Output:
1. Phased roadmap (Q1-Q4) with milestones
2. Risk register: top 5 risks with likelihood and mitigation
3. Dependencies between workstreams
4. Quick wins achievable in Q1 (build credibility)
5. KPIs to demonstrate progress to leadership
```

### Executive Summary for Database Incident

```
>>> Write an executive summary of this database incident for the VP of Engineering
and CTO audience. They are technically literate but not database specialists.

Incident details:
- Duration: [X hours]
- Impact: [describe user impact, revenue/transaction impact if known]
- Root cause: [technical description]
- Resolution: [what was done]
- Prevention: [what changes will prevent recurrence]

Tone: factual, no blame, action-oriented
Length: max 1 page
Structure: What happened | Why | What we did | What we're doing next
Avoid: jargon (explain any necessary technical terms in parentheses)
```

---

## Budget & Cost Optimization

### License Cost Analysis

```
>>> Help me build a business case for migrating from Oracle Enterprise Edition
to PostgreSQL.

Current Oracle costs (approximate):
- 4 processor licenses (Oracle EE): [quote cost if known, else use $47,500/processor/year as estimate]
- Annual support (22% of license): [calculated]
- Oracle RAC licenses: 2 nodes
- Hardware refresh in 18 months

PostgreSQL alternative:
- AWS RDS PostgreSQL or Aurora (I need a cost estimate)
- Required: equivalent HA, similar performance profile

Build a 3-year TCO comparison including:
1. License/subscription costs
2. Infrastructure costs
3. Migration one-time cost (estimate)
4. Operational cost difference (team effort)
5. Risk-adjusted NPV of the migration

Note any Oracle features we use that have no PostgreSQL equivalent
(flag these as migration cost drivers).
```
