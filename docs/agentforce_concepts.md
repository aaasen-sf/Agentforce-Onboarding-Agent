# Agentforce Concepts

A reference index for Agentforce architecture and components. Current as of Agentforce 2.0 (GA February 2025).

---

## What is Agentforce?

Agentforce is Salesforce's autonomous AI agent platform. Agents reason over context, decide which actions to take, and execute multi-step work — without requiring a human to drive each step. Unlike traditional chatbots or copilots, Agentforce agents operate on a plan-then-act loop powered by the **Atlas Reasoning Engine**.

Agentforce agents can be deployed across any channel (web chat, Slack, WhatsApp, SMS, voice, email, CRM sidebar), grounded in live Salesforce and Data Cloud data, and governed by the Einstein Trust Layer.

---

## Platform Architecture

```
User / Channel
      ↓
Einstein Trust Layer  ← PII masking, prompt injection defense, audit logging
      ↓
Atlas Reasoning Engine  ← plans, selects actions, evaluates outputs, iterates
      ↓
Topics / Instructions  ← defines scope and guardrails
      ↓
Actions  ← Flow, Apex, API, Prompt Template, Standard
      ↓
Data Sources  ← CRM, Data Cloud, Knowledge, External APIs
```

---

## Atlas Reasoning Engine

The core reasoning system behind every Agentforce agent. Rather than a single LLM call, Atlas runs a **plan-act-evaluate loop**:

1. **Understand** the user's intent from the conversation
2. **Plan** which Topics and Actions are relevant
3. **Act** by calling the appropriate actions and retrieving grounding data
4. **Evaluate** whether the result satisfies the intent
5. **Iterate** if the result is insufficient or a follow-up is needed

This loop allows agents to handle multi-step, ambiguous, or conditional tasks — not just single-turn Q&A. Atlas was significantly enhanced in Agentforce 2.0 with improved RAG (retrieval-augmented generation) including metadata enrichment and inline citations.

---

## Building Blocks

- **[Agent Types](agentforce_agent_types.md)** — pre-built agents (Service, SDR, Sales Coach, Personal Shopper, Merchant, Buyer, Campaign Optimizer, Field Service, HR, and custom) plus new agent templates added in 2025
- **[Topics](agentforce_topics.md)** — scopes that define what an agent is authorized to handle; each Topic groups related intents and maps to allowed Actions
- **[Actions](agentforce_actions.md)** — discrete tasks: Flow Actions, Apex Actions, API/External Actions, Prompt Template Actions, Standard Actions
- **[Data Cloud Grounding](agentforce_data_cloud_grounding.md)** — how Data Cloud grounds agents with real-time, unified, contextual data via RAG and vector search
- **[Einstein Trust Layer](agentforce_einstein_trust_layer.md)** — security, PII masking, audit trail, LLM gateway, and compliance controls

---

## Agent Builder

The no-code/low-code workspace for creating and managing agents. Supports three modes:

- **Natural language creation** — describe the agent in plain text; Agentforce auto-generates Topics, Instructions, and suggested Actions
- **Document-style editing** — structured UI to configure Topics, add Actions, set guardrails
- **Pro-code** — Apex, Flow, and MuleSoft for custom action logic

Agents are tested, iterated, and deployed from the same workspace. Testing consumes Flex Credits, so staging environments are used for validation before production.

---

## Deployment Channels

Agentforce agents can be deployed to:
- Web chat (embedded via Messaging for Web)
- Salesforce CRM sidebar (for internal Sales/Service use)
- Slack (via Agentforce for Slack — agents respond in channels and DMs)
- Mobile (iOS/Android via Salesforce Mobile SDK)
- Voice (Agentforce Voice — phone, web, mobile)
- SMS / WhatsApp / Facebook Messenger (via Messaging channels)
- Email (automated response workflows)

---

## Pricing (as of May 2025)

Agentforce uses a **consumption-based model** built on **Flex Credits**:

| Model | Details |
|-------|---------|
| Flex Credits | $0.10 per action (20 credits per action; 100K credits = $500) |
| Free allotment | 200,000 Flex Credits included with eligible orgs |
| Per-user license | Unlimited employee-facing agent use (launching Summer 2025) |
| Flex Agreement | Allows budget reallocation between employee licenses and digital labor credits |

A "conversation" that involves multiple agent actions will consume credits for each action taken — plan and test accordingly.

---

## Strategic Principles

**Agents augment, don't replace.** Handle volume autonomously; escalate complexity and relationships to humans with full context.

**Data maturity = agent quality.** A well-governed Data Cloud is a compounding competitive moat. Invest in it before agents, not after.

**Trust Layer first.** In regulated industries, configure masking, audit, and data residency before deploying any agent to production.

**Reuse existing automation.** Existing Flows and Apex become Actions. Agentforce composes with your investments — it doesn't replace them.

**ROI compounds.** Topics, Actions, and grounding data built for one agent accelerate the next. Treat each deployment as platform investment.
