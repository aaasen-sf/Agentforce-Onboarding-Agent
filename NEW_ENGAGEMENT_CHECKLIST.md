# New Engagement Checklist

Use this when starting an Agentforce engagement for a new customer. Follow the steps in order — the context gate in the Directive Architect persona will block scoring until the context file is complete.

---

## Step 1 — Directory Setup

Create a folder for the new customer and copy the blank context template:

```bash
# Replace acme-corp with your customer's name (lowercase, hyphenated)
cp projects/onboarding-agent/templates/customer-context.md customers/acme-corp/context.md
```

---

## Step 2 — Fill In the Context File

Open `customers/acme-corp/context.md` and complete all five sections. Use the checklist below to verify before invoking the skill.

### V2MOM Checklist
- [ ] Vision is a single, specific sentence (not generic — names the business transition underway)
- [ ] Values lists the customer's non-negotiables (not Salesforce benefits)
- [ ] Methods names specific product lines, channels, or operations where agents will deploy
- [ ] Obstacles lists real named blockers (data maturity, existing systems, org resistance)
- [ ] Measures includes at least 3 specific, quantifiable KPIs

### Stakeholder Power Map Checklist
- [ ] At least 5 stakeholders listed
- [ ] Each row includes: role, influence level, stance, what they care about, likely objection
- [ ] CISO or security gatekeeper is identified (required for any regulated industry)
- [ ] Executive sponsor is identified with their key KPI

### Technical Landscape Checklist
- [ ] All Salesforce clouds in production are listed
- [ ] Data Cloud status is one of: `Not in scope` / `Under evaluation` / `Partially implemented` / `Active`
- [ ] Agentforce status is noted (not yet licensed / licensed / pilot in progress)
- [ ] Existing Flows and Apex investments are noted (so the persona doesn't recommend rebuilding them)
- [ ] Scale indicators are included (users, ticket volume, etc.)

### Data Landscape Checklist
- [ ] Grounding data sources are listed with location (Salesforce object vs. external system) and quality status
- [ ] Data Cloud status matches Technical Landscape — not contradicted
- [ ] Any existing calculated insights or AI scores are noted
- [ ] Data quality risks are named explicitly (not "data may have issues" — name the gap)
- [ ] Non-Salesforce systems that own relevant data are listed with integration method and latency
- [ ] Data access restrictions and regulated data categories are identified

### AI Governance Checklist
- [ ] Einstein Trust Layer configuration is specified: zero retention, PII masking rules, toxicity filter, grounding-only mode
- [ ] HITL requirements are defined for each agent — which actions require human review before execution
- [ ] Escalation protocol is documented — routing rules, fallback behavior, SLA for human response
- [ ] Prohibited actions list is complete and specific
- [ ] Audit and compliance requirements are named — frameworks in scope (SOX, HIPAA, FedRAMP, GDPR, etc.)
- [ ] AI Governance Owner is identified by name or role — this is the production deployment gate

---

## Step 3 — Gather Context with AI Assistance

Use these prompt templates to populate the context file faster. Run them in Claude Code before filling in `context.md`.

### Internet Search (for public company context)
```
Search for [Client Name] annual report, most recent earnings call transcript, and any AI 
or digital transformation press releases from the last 12 months. Summarize:
1. Their stated strategic direction and key business transition underway
2. Key financial pressures (revenue mix, margin, growth targets)
3. Any Salesforce, AI, or automation-specific mentions
4. Named executive priorities or stated KPIs

Use this to draft the Vision, Values, and Obstacles fields in the V2MOM section.
```

### org62 (for Salesforce account context)
```
In org62, search for the [Client Name] account. Retrieve and summarize:
1. Which Salesforce products/clouds they own (active licenses)
2. Open opportunities and their stage
3. Recent activity notes and any AI or Agentforce discussions
4. Contract details and renewal dates
5. Named contacts and their roles

Use this to populate the Technical Landscape (Clouds section) and validate the 
Stakeholder Power Map roles.
```


Use this to populate or validate the Stakeholder Power Map and Obstacles sections.
```

---

## Step 4 — First Scoring Session

Once the context file is complete:

- [ ] Invoke `/onboarding-agent acme-corp` in Claude Code or Cursor
- [ ] Confirm the context gate passes (the AI confirms it has read your context and proceeds)
- [ ] Obtain or create a use case backlog — even 5–10 items is enough to start. Options:
  - Paste a plain list of use case names
  - Upload a CSV or Excel file and the persona will parse it first
  - Ask: *"Based on the context and the Agentforce agent types, what are the 10 most likely use cases for [Client Name]?"*
- [ ] Review scored output — note all High Priority (8–10) and Medium (5–7) items
- [ ] Review Discovery Blueprints auto-generated for High Priority use cases
- [ ] Identify Phase 1 candidates: High Priority + lowest dependency (highest Implementation Complexity score)

---

## Downstream Artifact Patterns

Once scoring is complete, these are the typical artifacts to build next.

| Artifact | When to Create |
|---|---|
| Stakeholder Prioritization Briefing | After first scoring session — before any customer-facing meeting |
| Executive Presentation | Before exec alignment or sign-off meeting |
| Interactive Scoring Matrix | For customer-facing workshops and prioritization sessions |
| Account Planning Tool | For AE/CSM account planning integration |
