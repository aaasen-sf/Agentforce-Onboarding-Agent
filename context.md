# Customer Context: [Client Name]

This file is the active engagement context read by the Directive Architect persona when `/onboarding-agent` is invoked without a customer argument.

**To load a specific customer:** invoke `/onboarding-agent [customer-name]` instead (e.g., `/onboarding-agent cisco`). The skill will read `customers/[customer-name]/context.md` automatically.

**To start a new engagement:** copy `templates/customer-context.md` to `customers/[new-customer-name]/context.md`, fill it in, then invoke `/onboarding-agent [new-customer-name]`.

---

## Strategic Alignment (V2MOM)

- **Vision:** [Client Name]'s strategic outcome — what are they becoming?
- **Values:** The non-negotiables for their leadership team.
- **Methods:** How Agentforce fits their strategy.
- **Obstacles:** Named blockers — data maturity, system complexity, organizational resistance.
- **Measures:** [At least 3 specific, quantifiable KPIs]

---

## Stakeholder Power Map

- [Executive Sponsor]: [Role] | [Influence] | [Stance] — [What they care about]; objection: "[Expected pushback]"
- [Technical Champion]: [Role] | [Influence] | [Stance] — [What they care about]; objection: "[Expected pushback]"
- [Budget Approver]: [Role] | [Influence] | [Stance] — [What they care about]; objection: "[Expected pushback]"
- [End User Champion]: [Role] | [Influence] | [Stance] — [What they care about]; objection: "[Expected pushback]"
- [Gatekeeper]: [Role] | [Influence] | [Stance] — [What they care about]; objection: "[Expected pushback]"

---

## Technical Landscape

- **Clouds:** [Salesforce clouds in production]
- **Data Cloud:** [Not in scope / Under evaluation / Partially implemented / Active]
- **Agentforce:** [Current status]
- **Data Readiness:** [Structured data available for grounding]
- **Existing Automation:** [Flows, Apex, integrations]
- **Scale:** [Users, employees, transaction volume]
- **Co-existing Platforms:** [Non-Salesforce systems]

---

## Data Landscape

- **Grounding Data Sources:** [List specific datasets that would ground agents — knowledge base articles, case histories, product catalogs, contract/entitlement records, pricing tables, partner data. For each: where it lives, how structured it is, and whether it is current/maintained.]
- **Data Cloud Status:** [Not in scope / Under evaluation / Partially implemented / Active. If active or partial, list which data streams are connected and what Unified Profile fields are populated.]
- **Calculated Insights / Scores:** [Existing AI scores, propensity models, health scores, or calculated fields agents could surface — e.g., renewal risk score, lead score, churn propensity.]
- **Data Quality Risks:** [Known gaps, stale data, inconsistent formats, or missing fields that would limit grounding quality.]
- **Systems Architecture:** [Key non-Salesforce systems that own relevant data — ERP, data warehouse, product telemetry, identity provider. Note integration method (MuleSoft, API, ETL) and latency (real-time, daily batch, etc.).]
- **Data Access / Permissions:** [Data access restrictions relevant to agents — row-level security, org-wide defaults, regulated data categories (PII, PHI, PCI, government classified).]

---

## AI Governance

- **Einstein Trust Layer Configuration:** [Zero data retention (yes/no), PII dynamic masking rules (which fields, which contexts), toxicity filtering (on/off), grounding only mode (on/off). Note any fields requiring custom masking rules.]
- **Human-in-the-Loop (HITL) Requirements:** [Which agent actions require human review before execution — external communications, contract modifications, financial approvals, escalations. Define escalation path and handoff mechanism for each.]
- **Escalation Protocol:** [How agents hand off to humans — routing rules, fallback behavior when confidence is low, SLA for human response after escalation, how agent surfaces context to the receiving human.]
- **Prohibited Actions:** [Explicit list of what agents must never do — e.g., quote a price without CPQ validation, access data outside the user's profile, take irreversible actions without confirmation.]
- **Audit & Compliance:** [Audit trail requirements — which interactions must be logged, where, retention period, who has access. Regulatory frameworks in scope: SOX, HIPAA, FedRAMP, GDPR, MiFID II, CCPA.]
- **Ethics & Toxicity:** [Toxicity filter configuration — threshold settings, blocked content categories. Industry-specific sensitivities (e.g., no medical advice, financial disclaimers required).]
- **Model Risk / Hallucination Mitigation:** [Grounding-only enforcement, confidence thresholds, red-teaming or adversarial testing requirements before go-live.]
- **AI Governance Owner:** [Who inside the customer org owns AI governance approval — CISO, Chief Privacy Officer, AI Ethics board. Name the person or role. This gate must be cleared before production deployment.]
