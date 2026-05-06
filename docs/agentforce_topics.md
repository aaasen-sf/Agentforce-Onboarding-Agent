# Agentforce Topics

Topics define the scope of what an agent is authorized to handle. Each Topic groups related intents, sets guardrails on agent behavior, and maps to the Actions the agent can invoke to resolve them.

In Agentforce 2.0, Topics can be configured via natural language Instructions alongside traditional structured configuration. Each agent can have multiple Topics; the Atlas Reasoning Engine selects the most relevant Topic based on the user's input.

---

## Service & Support

**Case Deflection & Self-Service Resolution**
Handles common inbound inquiries end-to-end without human involvement. Highest volume, fastest ROI in most service deployments.

**Order Status & Management**
Surfaces real-time order, shipment, and fulfillment data. Reduces inbound contact volume significantly in commerce-heavy orgs. Best grounded in OMS data harmonized via Data Cloud.

**Returns & Refunds Processing**
Guides customers through return eligibility, initiates return orders, and issues refunds within policy guardrails. Requires clear policy rules encoded in Instructions or Knowledge.

**Billing Inquiry & Dispute Management**
Answers invoice questions, explains charges, and routes disputes to the right team with full context. High sensitivity — configure PII masking for financial data in the Trust Layer.

**Password Reset & Account Access**
High-frequency, low-complexity deflection. Frees agents for higher-value interactions immediately. Combine with identity verification Flow for security compliance.

**Appointment & Callback Scheduling**
Books, reschedules, and cancels appointments or callbacks without agent involvement. Integrates with Salesforce Scheduler or external calendar systems.

**Product Troubleshooting & How-To Guidance**
Grounds responses in Knowledge articles and product documentation to resolve technical issues conversationally. Vector search quality is the primary driver of answer quality here.

**Escalation & Warm Handoff Management**
Recognizes when autonomous resolution isn't possible and hands off to a human with full conversation context, transcript, and suggested next steps. Should be configured on every customer-facing agent.

---

## Sales

**Inbound Lead Qualification**
Engages new leads immediately, asks discovery questions, scores fit, and routes to the right rep or books a meeting. Ground in Data Cloud for firmographic and intent data enrichment.

**Meeting & Demo Scheduling**
Handles scheduling logistics end-to-end — removes friction from the top of the funnel without rep involvement.

**Competitive Objection Handling**
Provides reps with real-time battle cards and talk tracks during deal cycles. Ground in Knowledge base via vector search for current competitive content.

**Quote & Proposal Assistance**
Guides reps through CPQ inputs, surfaces discounting guardrails, and drafts proposal summaries. Integrates with Salesforce CPQ or Revenue Cloud.

**Deal Coaching & Next Best Action**
Analyzes open opportunities and recommends specific actions to advance the deal based on stage, engagement, and historical win patterns. Ground in Einstein Next Best Action and Data Cloud calculated insights.

**Pipeline Review & Forecast Preparation**
Surfaces at-risk deals, flags stale opportunities, and prepares reps for forecast calls. High value for front-line managers running weekly pipeline reviews.

---

## Marketing

**Audience Segmentation Recommendations**
Recommends segment splits based on engagement data, purchase history, and campaign performance. Requires Data Cloud segment activation.

**Campaign Performance Analysis**
Answers natural language questions about campaign metrics and surfaces optimization recommendations. Ground in Marketing Cloud Intelligence (Datorama) or Data Cloud reporting objects.

**Content & Offer Personalization**
Suggests messaging variations and offers tailored to specific segments or individual profiles. Leverage Prompt Template Actions for LLM-assisted content generation within guardrails.

---

## Commerce

**Conversational Product Discovery**
Helps shoppers find the right product through natural language — replaces keyword search with guided dialogue. Ground in Commerce Cloud catalog and Data Cloud behavioral profiles.

**Cart Recovery & Upsell**
Re-engages abandoned carts and recommends complementary products at the right moment. Trigger via real-time Data Cloud event streams.

**Post-Purchase Support**
Handles order tracking, delivery exceptions, and return initiation without involving a human agent. Integrates with OMS and logistics provider APIs.

**Loyalty & Rewards Inquiries**
Surfaces loyalty tier, points balance, reward availability, and tier progress. High deflection value for loyalty-heavy brands.

---

## Field Service

**Pre-Visit Briefing**
Gives technicians a natural language summary of the job, asset history, and customer notes before arriving on site. Reduces prep time and increases first-visit fix rates.

**On-Site Troubleshooting Guidance**
Surfaces relevant Knowledge articles, past work orders, and repair procedures in real time during the job. Optimized for mobile — responses must be concise and action-oriented.

**Work Order Creation & Scheduling**
Creates and dispatches work orders based on customer-reported issues, availability, and technician skills. Integrates with Field Service Lightning scheduling optimizer.

---

## HR & Internal Operations

**PTO, Benefits & Policy Inquiries**
Answers employee questions grounded in HR policy documents — highest-volume HR deflection opportunity. Keep Knowledge articles current; content freshness directly impacts answer accuracy.

**Onboarding Task Guidance**
Walks new hires through checklists, deadlines, and system setup step by step. Trigger proactively based on start date rather than waiting for employee questions.

**IT Help Desk & Access Requests**
Handles password resets, software requests, and common IT issues before routing to IT staff. Integrate with ITSM systems (ServiceNow, Jira Service Management) via API Actions.

**Expense & Procurement Requests**
Guides employees through submission workflows and policy compliance checks. High value for orgs with complex approval chains or frequent policy questions.

---

## Topic Design Principles

**Be specific about scope.** Broad Topics with vague Instructions lead to misrouted queries and inconsistent behavior. Narrow Topics with clear guardrails perform better.

**Define what the agent should NOT do.** Instructions should include explicit out-of-scope statements — "Do not discuss competitor products," "Do not make pricing commitments without a rep."

**Map each Topic to at least one Action.** A Topic with no Actions can only answer questions from grounding data — it cannot take action. Most business-value Topics require at least one transactional Action.

**Test classification before go-live.** The most common failure mode in early Agentforce deployments is Topic misclassification — the agent picks the wrong Topic for an input. Test with a broad range of phrasings during UAT.
