# Agentforce Data Cloud Grounding

---

## What "Grounding" Means

Grounding connects an agent's reasoning to real, current, contextual data — rather than relying solely on the LLM's training knowledge. Without grounding, an agent speaks in generalities. With grounding, it can say *"Your last order shipped yesterday and is arriving Thursday"* or *"Based on your plan, you have 3 open support cases from last month."*

Data Cloud is Salesforce's primary grounding layer for Agentforce. It acts as the unified data substrate that agents query at runtime to personalize, contextualize, and act with precision. Data quality directly determines agent quality — grounding strategy must be scoped and validated before agent build begins.

---

## How Data Cloud Grounds an Agent: The Mechanics

### 1. Unified Profiles as Context
Data Cloud harmonizes data from CRM, commerce, marketing, service, and external sources into a single **Unified Individual** or **Unified Account** profile via Identity Resolution. When an agent session starts, it retrieves this profile to understand who it's talking to — purchase history, service history, segment membership, propensity scores, entitlements, and more.

**Identity Resolution** deduplicates records from multiple sources using configurable match rules (email, phone, loyalty ID, etc.) to produce a single, canonical profile. The quality of this deduplication determines whether the agent sees a complete or fragmented picture of the customer.

### 2. Real-Time Retrieval via RAG
Agentforce uses **Retrieval-Augmented Generation (RAG)** to pull relevant data from Data Cloud at query time and inject it into the Atlas Reasoning Engine's prompt context. Agentforce 2.0 enhanced this with **metadata enrichment** — retrieved content is tagged with source, freshness, and relevance signals — and **inline citations**, so agents can attribute their answers to specific grounding sources.

### 3. Vector Search on Unstructured Data
Data Cloud supports **vector embeddings** on unstructured content — Knowledge articles, PDFs, product documentation, internal policies, contracts. Agents use semantic vector search to retrieve the most relevant content chunks for a given query, enabling nuanced answers grounded in proprietary content that go beyond keyword matching.

Content quality governs retrieval quality: well-structured, current, comprehensive Knowledge articles produce better agent answers than incomplete or outdated ones.

### 4. Data Spaces
**Data Spaces** are logical partitions within a Data Cloud org that isolate data by business unit, brand, geography, or use case. Agents can be scoped to a specific Data Space, ensuring they only access data relevant to their deployment context. Critical for multi-brand orgs or orgs with strict data segregation requirements.

### 5. Data Cloud Actions
Agents can query Data Cloud directly as a **Data Cloud Action** — retrieving segments, calculated insights, profile attributes, and related objects without needing a custom Apex class or Flow. This is the preferred pattern for personalization use cases where profile data needs to be retrieved dynamically at runtime.

### 6. Einstein Trust Layer as the Gateway
All data retrieved from Data Cloud passes through the **Einstein Trust Layer**, which masks PII, logs all retrievals for audit, and enforces data access policies before data enters the LLM prompt. No raw PII ever reaches the external LLM provider.

---

## Data Cloud Objects Most Commonly Used for Grounding

**Unified Individual / Unified Account**
The core profile object. Harmonizes identity across all connected sources into a single, deduplicated record. The foundation of any personalized agent interaction.

**Calculated Insights**
Pre-computed metrics and scores — LTV, churn propensity, engagement score, product affinity, NPS — available as attributes on the profile. Agents retrieve these without running complex queries at runtime, which is both faster and more reliable than ad hoc computation.

**Segments**
Real-time segment membership. Agents can check which segments a customer belongs to and adjust responses, offers, or routing logic accordingly (e.g., handle VIP customers differently, apply different escalation thresholds for high-churn-risk accounts).

**Related Objects (DMOs — Data Model Objects)**
Harmonized versions of standard Salesforce objects — Cases, Orders, Opportunities, Contracts — enriched with cross-source data. DMOs are the primary way transactional history is surfaced to agents.

**Vector Embeddings (Unstructured Data)**
Embedded versions of Knowledge articles, PDFs, product docs, internal policies, and other content. Enables semantic search so agents retrieve conceptually relevant content, not just keyword matches.

**Data Streams**
Real-time event data — web behavior, mobile interactions, IoT signals, clickstream — streamed into Data Cloud and available for agent context within seconds of the triggering event. Powers real-time personalization and triggers (e.g., trigger a cart recovery agent within 60 seconds of abandonment).

---

## Key Grounding Use Cases by Domain

**Service & Support**
- Surface a customer's full case history, product ownership, and prior resolutions before the agent responds
- Retrieve entitlement and SLA data to determine what support level the customer qualifies for
- Ground troubleshooting responses in product-specific Knowledge articles matched by vector search
- Identify VIP or high-churn-risk customers and adjust agent tone, offers, or escalation thresholds accordingly

**Sales**
- Pull Account 360 data — recent activity, open opportunities, product usage, NPS scores — to personalize outreach
- Retrieve propensity-to-buy scores and recommended products from Calculated Insights
- Ground competitive objection handling in current battle card content via vector search
- Identify whitespace opportunities based on product adoption gaps across the account

**Marketing**
- Segment audiences in real time based on behavioral signals, purchase intent, and lifecycle stage
- Ground campaign recommendations in historical engagement data and segment performance
- Personalize offers at the individual level using unified profile attributes and predictive scores
- Trigger journey enrollment based on real-time events streamed into Data Cloud

**Commerce**
- Power personal shopper recommendations using purchase history, browse behavior, and affinity scores
- Ground cart recovery messaging in specific abandoned items, customer tier, and discount eligibility
- Retrieve loyalty status, points balance, and reward eligibility in real time during checkout conversations
- Use predicted lifetime value to determine offer aggressiveness or free shipping thresholds

**Field Service**
- Pull asset history, warranty status, and prior service records before a technician arrives on site
- Retrieve parts inventory levels from external systems harmonized into Data Cloud
- Surface customer satisfaction scores and known sensitivities to brief the technician before the visit

**HR & Internal**
- Ground policy answers in the most current version of internal HR documentation via vector search
- Retrieve employee benefit elections, PTO balances, and onboarding task status from unified employee profiles
- Personalize onboarding guidance based on role, department, and start date

---

## Strategic Considerations for Grounding Quality

**Data quality is agent quality.**
An agent grounded in incomplete or inconsistent data will give incomplete or inconsistent answers. Data Cloud governance — identity resolution, deduplication, and data hygiene — is a prerequisite for high-performing agents, not an afterthought.

**Calculated Insights reduce latency and improve reliability.**
Pre-computing scores and metrics as Calculated Insights is significantly faster than having the agent query raw data at runtime. Design for performance by pushing complexity into the data layer. Agents that compute too much at runtime introduce latency and consume more Flex Credits.

**Vector search quality depends on content quality.**
The agent can only retrieve Knowledge as good as what's been written. Content governance — keeping articles current, structured, and comprehensive — directly impacts agent answer quality. Treat Knowledge as a product, not a wiki.

**Data Spaces must be planned before deployment.**
Decide Data Space scoping early. Retrofitting Data Space boundaries after data has been ingested and agents deployed is operationally expensive. Multi-brand or multi-region orgs should treat this as a Day 1 architecture decision.

**Consent and data access must be modeled deliberately.**
Data Cloud respects Salesforce permission sets and data access policies. Ensure profile data, segment membership, and calculated insights are accessible to the integration user powering the agent — and that PII handling is configured in the Einstein Trust Layer before go-live. Confirm that consent and data use agreements permit AI-driven processing, especially for behavioral or third-party enrichment data.

**Grounding is a compounding investment.**
Each new data source connected to Data Cloud, each new Calculated Insight built, and each new Knowledge article written makes every agent smarter. Organizations that invest in Data Cloud maturity early create a compounding advantage over time. Frame it to customers as infrastructure, not a one-time project.
