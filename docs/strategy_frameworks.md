# Agentforce Strategy Frameworks

*This document is a work in progress. Add readiness assessments, ROI models, and governance frameworks here as engagements complete.*

---

## Agentforce Readiness Assessment

Use this framework to assess a customer's readiness to begin an Agentforce implementation.

### Dimension 1: Data Readiness (0–3)
- 3 — Key Salesforce objects are clean, structured, and grounded. Data Cloud is active with at least one stream connected.
- 2 — Core objects exist but require cleanup or Data Cloud is under evaluation.
- 1 — Relevant data is in Salesforce but quality is uncertain or grounding is not yet scoped.
- 0 — Critical data lives outside Salesforce with no integration path defined.

### Dimension 2: Process Clarity (0–3)
- 3 — Use cases are well-defined, documented, and owned by a named stakeholder.
- 2 — Use cases are identified but scope boundaries need clarification.
- 1 — General intent exists but specific processes haven't been scoped.
- 0 — "We want AI" with no defined problem.

### Dimension 3: Technical Maturity (0–3)
- 3 — Mature Flows and Apex investments that can become Actions immediately.
- 2 — Some automation exists; gap analysis needed.
- 1 — Limited automation; build-from-scratch dependency.
- 0 — No automation foundation; Agentforce would be the first significant Salesforce feature build.

### Dimension 4: Stakeholder Alignment (0–3)
- 3 — Executive sponsor + technical champion + end user champion all identified and aligned.
- 2 — Executive sponsor identified; champions not yet confirmed.
- 1 — Mid-level champions only; no executive sponsor.
- 0 — No clear owner; competing priorities among stakeholders.

### Dimension 5: Governance Readiness (0–3)
- 3 — AI governance framework exists; Einstein Trust Layer requirements defined; HITL requirements documented.
- 2 — Some governance thinking done; gaps to fill before go-live.
- 1 — Trust Layer not yet configured; governance owner not identified.
- 0 — No governance framework; high-risk regulated use cases under consideration.

**Total Score:** 0–15

| Score | Readiness Stage | Recommended Action |
|-------|----------------|-------------------|
| 12–15 | Ready to Build | Proceed to use case scoring and pilot scoping |
| 8–11 | Nearly Ready | Address 1–2 gaps in parallel with design work |
| 4–7 | Foundational Work Needed | Fix data, process, or governance gaps before build |
| 0–3 | Pre-Readiness | Start with a discovery engagement; do not design agents yet |

---

## ROI Framework

*Add validated ROI models from completed engagements here. Format: use case + baseline + outcome + evidence source.*

---

## Governance Framework

*Add Agentforce governance templates here — Trust Layer configuration checklists, HITL decision trees, and AI governance review processes.*
