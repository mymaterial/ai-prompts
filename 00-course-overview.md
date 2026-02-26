# Prompt Engineering for Database Professionals
## Course Overview

> **Audience:** Database Engineers, DBAs, and DBA Managers with 5+ years experience on Oracle, MySQL, or PostgreSQL
> **Goal:** Use AI/LLM tools as a force multiplier — without surrendering judgement or introducing risk
> **Format:** 12 modules, self-paced, example-driven

---

## Why This Course Exists

LLMs do not replace a senior DBA. They amplify one. A 10-year DBA who prompts well produces output that a junior engineer cannot replicate — because the quality of the output is bounded by the quality of the question, and great questions require deep domain knowledge.

This course teaches you to think in prompts the way you already think in SQL: precisely, contextually, and with explicit intent.

---

## Learning Paths

### Path A — DB Engineer / Developer DBA
Focus on modules: 01, 02, 03, 06, 09, 11
Outcome: Faster query authoring, schema reviews, migration scripts

### Path B — Production DBA / DBA Lead
Focus on modules: 01, 04, 05, 06, 07, 09, 10, 11
Outcome: Faster incident triage, RCA drafts, runbook generation

### Path C — DBA Manager / Architect
Focus on modules: 01, 08, 09, 10, 11
Outcome: Better vendor evaluation, capacity planning, team documentation

---

## Module Index

| # | Title | Primary Role | Key Skill |
|---|-------|-------------|-----------|
| 01 | Foundations of Prompt Engineering | All | Mental model, prompt anatomy |
| 02 | SQL Query Crafting & Optimization | DB Engineer | Query generation, explain plans |
| 03 | Schema Design & DDL | DB Engineer | Normalization, partitioning |
| 04 | Performance Tuning Prompts | DBA | Index analysis, wait events |
| 05 | Incident Response & RCA | DBA | Diagnosis, timeline, postmortem |
| 06 | Migrations & Change Management | DB Engineer / DBA | Oracle→PG, upgrades, ETL |
| 07 | Security, Compliance & Audit | DBA | RBAC, PII, encryption |
| 08 | The DBA Manager Role | DBA Manager | Capacity, vendor eval, hiring |
| 09 | Advanced Techniques | All | Chain-of-thought, few-shot, personas |
| 10 | Trade-offs, Risks & When NOT to Use AI | All | Hallucination, trust boundaries |
| 11 | Quick Reference Prompt Library | All | 50+ copy-paste prompts |

---

## How to Use This Course

1. **Read module 01 first** — the mental model applies everywhere
2. **Work your path** — skip modules outside your role initially
3. **Adapt every prompt** — treat examples as templates, not final answers
4. **Module 10 is mandatory** — every role must understand the failure modes

---

## Tools This Course Applies To

- ChatGPT (GPT-4o / o1)
- Claude (Sonnet / Opus)
- Google Gemini (Pro / Ultra)
- GitHub Copilot Chat
- Amazon Q Developer
- Any LLM with a chat interface

The prompting techniques are model-agnostic. Where model behavior differs, notes are included.

---

## Conventions Used

```
[PLACEHOLDER]     = replace with your actual value
[CONTEXT BLOCK]   = paste schema, explain plan, or logs here
>>>               = prompt you send
<<<               = expected LLM response shape
⚠️  RISK          = hallucination or trust risk noted
✅  SAFE           = low-risk prompt, output is verifiable
```
