# Agentforce Agent Types

Pre-built agent templates available out of the box, plus fully custom agents via Agent Builder. Current as of Agentforce 2.0 (GA February 2025).

---

### 1. Service Agent
Handles end-to-end customer service interactions autonomously across chat, email, messaging, and voice — resolving cases without human intervention.

**Key Features**
- Case resolution, order management, password resets, billing inquiries
- Escalation to human agents with full conversation context and recommended next steps
- Grounded in Data Cloud unified profiles, Knowledge articles, and entitlement data
- Supports Messaging for Web, Slack, WhatsApp, SMS, and voice channels

**Strategic Value**
- Deflect volume from human agents with 24/7 coverage without added headcount
- Enforce consistent brand and policy adherence at scale
- Reduces cost-per-contact significantly in high-volume service orgs

**KPIs:** Containment rate, CSAT, AHT reduction, cost per contact, first contact resolution, escalation rate, time-to-resolution

---

### 2. SDR Agent (Sales Development Rep)
Qualifies inbound leads autonomously — engages prospects via email/chat, asks discovery questions, and books meetings for human reps.

**Key Features**
- Personalized outreach using CRM and Data Cloud context (account history, intent signals, prior interactions)
- Meeting scheduling via calendar integration (Salesforce Meetings, Google Calendar, Outlook)
- Automatic follow-up on stale or unresponsive leads
- Hands off to human rep with full qualification summary

**Strategic Value**
- Scale pipeline generation without scaling headcount
- Ensure no lead goes untouched regardless of rep bandwidth
- Free reps to focus on closing, not qualifying

**KPIs:** Lead response time, MQL-to-SQL rate, meetings booked per week, pipeline influenced, lead coverage rate

---

### 3. Sales Coach Agent
A practice partner for sales reps — runs role-play simulations, scores performance, and provides deal-specific coaching.

**Key Features**
- Role-play objection handling with an AI "buyer" persona
- Scores call recordings and surfaces skill gaps against methodology (MEDDIC, Challenger, etc.)
- Deal-specific coaching based on live Opportunity data, stage, and competitive context
- Manager dashboard with rep performance trends

**Strategic Value**
- Accelerate rep ramp time and methodology adoption
- Give managers data-driven coaching instead of gut feel
- Democratize top-performer behaviors across the team

**KPIs:** Time to first deal, ramp time reduction, rep confidence scores, win rate improvement, quota attainment

---

### 4. Personal Shopper Agent (Commerce)
Conversational shopping assistant embedded in storefronts — recommends products, answers questions, and guides checkout.

**Key Features**
- Natural language product discovery (replaces keyword search with guided dialogue)
- Personalized recommendations via Data Cloud (purchase history, browse behavior, affinity scores)
- Cart recovery and upsell prompts
- Post-purchase support (order tracking, returns initiation)

**Strategic Value**
- Increase conversion from browsing sessions
- Reduce returns through better product-fit guidance
- Capture revenue from abandoned carts

**KPIs:** Conversion rate, AOV, return rate, repeat purchase rate, cart abandonment rate, revenue per session

---

### 5. Merchant Agent (Commerce)
Helps merchants manage storefronts — answers questions about promotions, inventory, and performance, and recommends actions.

**Key Features**
- Natural language access to store analytics and performance data
- Promotion setup and campaign suggestions
- Inventory and catalog management assistance
- Surfaces anomalies (stockouts, pricing errors, underperforming listings)

**Strategic Value**
- Reduce time merchants spend in dashboards
- Empower non-technical merchants to act independently
- Improve operational efficiency across large catalogs

**KPIs:** Merchant time-to-insight, promo launch speed, GMV lift, catalog accuracy, stockout reduction

---

### 6. Buyer Agent (B2B Commerce)
Assists procurement buyers in finding products, getting quotes, checking order status, and managing purchasing workflows.

**Key Features**
- Guided purchasing across large, complex catalogs
- Contract and negotiated pricing visibility
- Order tracking and exception management
- PO workflow assistance and approval routing

**Strategic Value**
- Reduce friction in B2B buying cycles
- Increase buyer self-service and reduce inbound support load
- Strengthen buyer-supplier relationships through responsiveness

**KPIs:** Time-to-quote, reorder rate, support ticket deflection, PO cycle time, buyer satisfaction, renewal rate

---

### 7. Campaign Optimizer Agent (Marketing)
Analyzes campaign performance and autonomously adjusts targeting, content, and send times to improve outcomes.

**Key Features**
- Audience segmentation recommendations based on engagement data and behavioral signals
- A/B test analysis and autonomous iteration on underperforming variants
- Cross-channel performance insights (email, SMS, social, paid)
- Journey optimization recommendations

**Strategic Value**
- Free marketers to focus on strategy, not execution loops
- Enable continuous optimization without manual intervention cycles
- Unify marketing impact measurement across channels

**KPIs:** Email open rate, CTR, conversion, campaign ROI, cost per acquisition, pipeline influenced, ROAS

---

### 8. Field Service Agent
Supports field technicians and dispatchers — surfaces job history, recommends next steps, manages scheduling, and handles post-visit follow-up.

**Key Features**
- Pre-visit briefing with asset history, warranty status, and customer notes
- Real-time troubleshooting guidance on mobile (Knowledge search, past work order patterns)
- Post-visit summary and follow-up automation
- Parts availability check and transfer request

**Strategic Value**
- Increase first-visit resolution rates
- Reduce reliance on back-office expert escalation in the field
- Cut admin burden on technicians (pre- and post-job paperwork)

**KPIs:** First-time fix rate, job prep time, truck rolls per work order, MTTR, technician utilization, SLA compliance

---

### 9. HR / Employee Service Agent
Handles internal employee inquiries — HR policies, benefits, PTO, onboarding, IT requests — reducing burden on HR and IT teams.

**Key Features**
- Self-service answers grounded in internal policy documents via vector search
- Onboarding task guidance and automated reminders
- Benefits enrollment and change assistance during open enrollment
- IT help desk triage and ticket creation

**Strategic Value**
- Scale HR support without adding headcount
- Deliver a consistent, compliant employee experience
- Reduce open enrollment support spikes

**KPIs:** HR ticket deflection rate, time-to-answer, new hire time-to-productivity, HR labor cost reduction, employee NPS

---

### 10. Custom Agents (Agent Builder)
Fully configurable agents built on the Agentforce platform — define the Topics, Actions, persona, grounding data, and channel deployment.

**Key Features**
- Natural language creation: describe the agent, Agentforce generates Topics and Instructions
- Composable with Flows, Apex, MuleSoft, and external APIs via API/External Actions
- Einstein Trust Layer applied automatically across all agents
- Pre-built Skills Library (Agentforce 2.0): reusable action packages spanning CRM, Slack, Tableau, and AppExchange partners
- Agent Script: hybrid mode combining deterministic workflow steps with LLM reasoning for high-compliance use cases

**Strategic Value**
- Build competitive differentiation via proprietary workflows
- Leverage and extend existing Salesforce automation investments
- Maintain enterprise-grade governance and auditability across any use case

**KPIs:** Varies by use case — time-to-deploy, automation reuse rate, audit compliance, data masking coverage

---

## Agentforce for Slack

Agentforce agents deployed into Slack operate natively within the Slack interface — not as a separate app. Users can @mention an agent in any channel or DM. Agents have access to pre-built Slack Actions (send messages, create canvases, search channels). Launched with Agentforce 2.0 in January 2025.

---

## Agentforce Voice

Launched in Agentforce 2.0, Voice extends agents to phone, web, and mobile voice interactions. Integrates with Salesforce's telephony ecosystem and supports warm handoff to live agents mid-call with full transcript context.

---

## Strategic Cross-Cutting Value Drivers

**Human + AI Collaboration**
Agents handle volume; humans handle complexity and relationships. Escalation is a first-class feature, not a fallback.

**Data Cloud Grounding**
Agents get smarter as your data matures. A well-governed Data Cloud is a compounding competitive moat.

**Einstein Trust Layer**
A single governance layer across all agents — covering data masking, audit trails, toxicity filtering, and LLM gateway controls. Non-negotiable for regulated industries.

**Unified Platform**
One platform across Sales, Service, Marketing, and Commerce reduces integration debt and creates a consistent agent experience for customers and employees.

**ROI Compounding**
Each agent deployment builds reusable institutional capital — Topics, Actions, and grounding data that accelerate every subsequent deployment.
