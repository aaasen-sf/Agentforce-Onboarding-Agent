# Customer Context: [Client Name]

This document is the [Client Name]-specific reference for all Agentforce strategy work. The Directive Architect persona reads this file before every response. **Do not proceed without completing all three sections** — placeholder text will trigger the context gate and block scoring.

---

## Strategic Alignment (V2MOM)

> **How to fill this in:** The V2MOM should reflect the customer's stated strategic priorities, not generic Salesforce benefits. Be specific: name the business transition underway, the financial pressure driving it, and the KPIs that matter to the executive sponsor. Vague measures like "improve efficiency" will fail the context gate.
>
> **To pull context from the internet:** Ask Claude — *"Search for [Client Name] recent annual report, earnings call transcript, and any AI or digital transformation announcements. Summarize: (1) their stated strategic direction, (2) key financial pressures, (3) any Salesforce or AI-specific mentions. Use this to draft the Vision and Obstacles fields below."*
>
> **To pull context from org62:** Ask Claude — *"In org62, find the [Client Name] account. Retrieve: active opportunities, owned Salesforce products, contract details, recent activity, and any notes about AI initiatives. Use this to populate the Technical Landscape section and validate the Measures field."*

- **Vision:** [One sentence — the strategic outcome this customer is trying to achieve. What are they becoming? e.g., "Shift from X to Y by doing Z."]
- **Values:** [What matters most to their leadership — the non-negotiables. e.g., ARR protection, partner ecosystem efficiency, security governance, AI credibility.]
- **Methods:** [How Agentforce fits their strategy — specific product lines, channels, or operations where agents would deploy.]
- **Obstacles:** [Named blockers — data maturity, system complexity, organizational resistance, procurement cycles, existing automation investments. Be specific.]
- **Measures:** [Quantifiable KPIs. Must include at least 3 specifics. e.g., "Containment rate, cost per contact, renewal rate, deal registration cycle time, rep productivity (opportunities per rep per quarter)."]

---

## Stakeholder Power Map

> **How to fill this in:** Identify the people who will approve, champion, or block this engagement. Each row needs: role, influence level (Critical / High / Medium / Low), stance (Supportive / Motivated / Neutral / Skeptical / Gatekeeper), what they care about, and their most likely objection. Five rows minimum.

- [Executive Sponsor — e.g., CIO/CDO]: [Role] | [Influence: Critical/High] | [Stance] — [What they care about]; objection: "[Expected pushback]"
- [Technical Champion — e.g., Platform Architect]: [Role] | [Influence: High] | [Stance] — [What they care about]; objection: "[Expected pushback]"
- [Budget Approver — e.g., VP Operations]: [Role] | [Influence: High] | [Stance] — [What they care about]; objection: "[Expected pushback]"
- [End User Champion — e.g., VP Sales / VP CX]: [Role] | [Influence: High] | [Stance] — [What they care about]; objection: "[Expected pushback]"
- [Gatekeeper — e.g., CISO / Legal / Procurement]: [Role] | [Influence: Critical] | [Stance] — [What they care about]; objection: "[Expected pushback]"

---

## Technical Landscape

> **How to fill this in:** The Data Cloud status field is required and must be one of the four options listed — this single answer determines which use cases are Phase 1 vs. Phase 3. The Existing Automation field is critical for the Directive Architect to avoid recommending rebuilds of working systems.

- **Clouds:** [Which Salesforce clouds are live in production — Sales Cloud, Service Cloud, Experience Cloud, Marketing Cloud, Revenue Cloud/CPQ, Field Service, Health Cloud, Financial Services Cloud, etc.]
- **Data Cloud:** [Choose one: Not in scope / Under evaluation / Partially implemented / Active. If active or partial, note what data streams are connected.]
- **Agentforce:** [Current status — Not yet deployed / Pilot in progress / Licenses purchased / Not yet licensed. Note any existing agent configuration if relevant.]
- **Data Readiness:** [What structured data exists that could ground agents — knowledge bases, case histories, product catalogs, entitlement records, partner data. Note quality issues explicitly.]
- **Existing Automation:** [Flows, Apex classes, Process Builder, third-party integrations in use. Agentforce must compose with these — list the most significant ones.]
- **Scale:** [Number of Salesforce users, employees, transaction volume, support ticket volume, or other scale indicators relevant to agent sizing.]
- **Co-existing Platforms:** [Non-Salesforce systems that matter — data warehouses, ERP, proprietary platforms, other CRMs. Note any integration complexity.]

---

## Data Landscape

> **How to fill this in:** This section drives grounding strategy. Be specific about what data exists, where it lives, and whether it is structured enough to use today. "We have a data warehouse" is not sufficient — name the objects, tables, or streams and their quality status. The Data Cloud readiness field here should match what is in Technical Landscape above.

- **Grounding Data Sources:** [List the specific datasets that would ground agents — e.g., knowledge base articles, case histories, product catalogs, contract/entitlement records, pricing tables, partner program data. For each, note: where it lives (Salesforce object, external system, file store), how structured it is, and whether it is current/maintained.]
- **Data Cloud Status:** [Repeat from Technical Landscape — Not in scope / Under evaluation / Partially implemented / Active. If active, list which data streams are connected and what Unified Profile fields are populated.]
- **Calculated Insights / Scores:** [Any existing AI scores, propensity models, health scores, or calculated fields that agents could surface — e.g., renewal risk score, product utilization score, lead score, churn propensity.]
- **Data Quality Risks:** [Known gaps, stale data, inconsistent formats, or missing fields that would limit grounding quality. Be explicit — vague grounding produces hallucinations.]
- **Systems Architecture:** [Key non-Salesforce systems that own relevant data — ERP, data warehouse, product telemetry platform, identity provider, partner portal backend. Note integration method (MuleSoft, direct API, ETL pipeline, manual sync) and latency (real-time, daily batch, etc.).]
- **Data Access / Permissions:** [Any data access restrictions relevant to agents — row-level security, org-wide defaults, partner data isolation requirements, regulated data categories (PII, PHI, PCI, government classified).]

---

## AI Governance

> **How to fill this in:** This section determines what the Einstein Trust Layer must be configured to enforce before go-live. Every field is a deployment prerequisite, not a post-launch consideration. For customers in regulated industries or with high security bars, complete this section before any agent architecture discussion.

- **Einstein Trust Layer Configuration:** [Required settings — zero data retention on LLM calls (yes/no), PII dynamic masking rules (which fields, which agent contexts), toxicity filtering (on/off), grounding only mode (on/off). Note any fields that require custom masking rules.]
- **Human-in-the-Loop (HITL) Requirements:** [Which agent actions require human review or approval before execution — e.g., any action that sends an external communication, modifies a contract, approves a financial request, or escalates a case. Define the escalation path and handoff mechanism for each.]
- **Escalation Protocol:** [How agents hand off to humans — routing rules, fallback behavior when confidence is low, SLA for human response after escalation, and how the agent surfaces context to the receiving human agent.]
- **Prohibited Actions:** [Explicit list of what agents must never do — e.g., quote a price without CPQ validation, access data outside the user's data access profile, take an irreversible action without confirmation, reference a competitor by name, disclose internal margin or pricing strategy.]
- **Audit & Compliance:** [Audit trail requirements — which interactions must be logged, where logs are stored, retention period, who has access. Note any regulatory frameworks that apply: SOX, HIPAA, FedRAMP, GDPR, MiFID II, CCPA.]
- **Ethics & Toxicity:** [Toxicity filter configuration — threshold settings, which content categories are blocked (hate speech, violence, self-harm, discriminatory content). Note any industry-specific sensitivities (e.g., healthcare agents must not provide medical advice; financial agents must include disclaimers).]
- **Model Risk / Hallucination Mitigation:** [Grounding-only enforcement (agents must cite a source, not generate from parametric memory), confidence thresholds for agent responses, and any red-teaming or adversarial testing requirements before go-live.]
- **AI Governance Owner:** [Who inside the customer org owns AI governance approval — typically CISO, Chief Privacy Officer, or AI Ethics board. Name the person or role. This is the gate that must be cleared before any production deployment.]

---

*Grounded in: [List sources used — e.g., "org62 account page (pulled 2026-05-04), [Client Name] FY2025 Annual Report"]*
