# Agentforce Actions

Actions are the discrete tasks an agent can perform within a Topic. The Atlas Reasoning Engine selects and invokes actions based on the user's intent and the current conversation context.

---

## Action Types

**Standard Actions**
Pre-built Salesforce actions — CRUD operations on standard objects, knowledge search, escalation. Available out of the box with no custom development.

**Flow Actions**
Invoke any Salesforce Flow (Screen Flow, Autolaunched Flow, or Scheduled Flow) as an agent action. This is the primary way to expose existing automation to agents. Most orgs have mature Flows that can be Action-enabled with minimal work.

**Apex Actions**
Invoke custom Apex methods. Used for complex business logic, governor-limit-sensitive operations, or integrations that can't be expressed in Flow. Requires Apex developer.

**API / External Actions**
Call external REST APIs directly from the agent. Configured with an OpenAPI spec so Agentforce understands the inputs, outputs, and authentication. Used for non-Salesforce systems (ERPs, proprietary databases, third-party services). MuleSoft's API Catalog can expose enterprise APIs as Agentforce Actions without custom coding.

**Prompt Template Actions**
Invoke a Salesforce Prompt Template — a governed, versioned prompt that can include grounding data, formatting instructions, and output constraints. Used for structured LLM generation within guardrails (e.g., draft a case summary, generate a personalized email, produce a sales briefing).

---

## Service & Support

**Look Up Case Status**
Queries Salesforce Cases by contact or order number and returns current status, owner, last update, and resolution notes.

**Create New Case**
Opens a new Case record from conversation context — sets subject, description, priority, and origin automatically. Optionally assigns to a queue or specific owner based on routing rules.

**Update Case Details**
Modifies an existing Case — adds notes, changes status, updates priority, or reassigns to a queue.

**Search Knowledge Base**
Retrieves relevant Knowledge articles based on the customer's described issue. Powered by vector search in Data Cloud for semantic matching beyond keyword lookup.

**Initiate Return or Exchange**
Creates a return order, validates eligibility against policy, and triggers fulfillment workflows.

**Process Refund**
Submits a refund request within defined policy guardrails and confirms the outcome to the customer.

**Look Up Order Status**
Retrieves order, shipment, and delivery status from OMS or Commerce Cloud. Integrates via API Action for non-Salesforce OMS systems.

**Cancel Order**
Validates cancellation eligibility and triggers the cancellation workflow.

**Reset Password / Unlock Account**
Triggers an identity verification flow and initiates a password reset or account unlock. Should always be wrapped in a verification Flow before execution.

**Schedule Appointment or Callback**
Books, reschedules, or cancels appointments using Salesforce Scheduler or an external scheduling integration via API Action.

**Escalate to Human Agent**
Transfers the conversation to a live agent queue with full context, transcript, and recommended next steps attached. Core to every customer-facing deployment.

**Send Follow-Up Communication**
Triggers an email or SMS confirmation, case summary, or follow-up survey post-interaction via Marketing Cloud or Messaging.

---

## Sales

**Qualify Lead**
Scores a lead against defined criteria and updates Lead Status, rating, and routing in Salesforce. Combine with a Data Cloud Action to enrich with firmographic and intent data.

**Enroll Lead in Nurture Sequence**
Adds a lead or contact to a Marketing Cloud or Account Engagement (Pardot) engagement program based on qualification outcome.

**Book Meeting**
Checks rep availability and creates a calendar event, sending invites to both prospect and rep. Integrates with Salesforce Meetings, Google Calendar, or Outlook.

**Create or Update Opportunity**
Generates a new Opportunity or updates stage, amount, close date, and next steps on an existing one.

**Generate Quote**
Initiates a CPQ or Revenue Cloud quote from Opportunity data, applying standard pricing and discount guardrails.

**Summarize Account or Deal**
Pulls a natural language briefing from Account, Opportunity, Activity, and Data Cloud data. Implemented as a Prompt Template Action grounded in live CRM data.

**Surface Competitive Battle Card**
Retrieves the relevant competitive positioning content based on identified competitor in the deal. Implemented via Knowledge vector search.

**Log Call or Meeting Notes**
Creates an Activity record and updates the Opportunity with key takeaways and next steps. Often combined with Einstein Conversation Insights for call recording analysis.

**Recommend Next Best Action**
Surfaces Einstein Next Best Action recommendations based on deal stage, engagement score, and historical win patterns.

**Flag Deal as At-Risk**
Updates Opportunity health indicators and alerts the rep and manager when risk signals are detected (e.g., champion left, no activity in 30 days, close date overdue).

---

## Marketing

**Build Audience Segment**
Creates or updates a Data Cloud segment based on natural language criteria.

**Retrieve Campaign Performance Metrics**
Pulls open rates, CTR, conversions, and pipeline influence for a specified campaign from Marketing Cloud Intelligence or Data Cloud.

**Recommend Content Variation**
Suggests subject lines, body copy, or offer adjustments based on segment engagement history. Implemented as a Prompt Template Action.

**Trigger Campaign Send**
Initiates or schedules a campaign send in Marketing Cloud for a specified segment and journey.

**Enroll Contact in Journey**
Adds an individual contact or segment to a Marketing Cloud Journey based on a triggering event.

---

## Commerce

**Search Product Catalog**
Returns relevant products based on natural language description, filters, and customer profile. Ground in Commerce Cloud catalog enriched in Data Cloud.

**Get Product Details**
Retrieves pricing, availability, specs, and reviews for a specific product.

**Add Item to Cart**
Adds a selected product to the customer's active cart.

**Apply Promo Code or Discount**
Validates and applies a promotional code to the active cart.

**Retrieve Cart Contents**
Returns current cart items, quantities, and totals for review or recovery.

**Initiate Checkout**
Advances the customer through the checkout flow — address, payment, and order confirmation.

**Look Up Loyalty Points or Status**
Returns the customer's current loyalty tier, points balance, and available rewards.

---

## Field Service

**Retrieve Work Order Details**
Returns job description, asset history, required parts, and customer notes for a scheduled work order.

**Search Knowledge for Repair Guidance**
Finds relevant repair procedures, manuals, and past resolution notes based on asset type and issue description. Semantic vector search for best results.

**Create Work Order**
Generates a new work order from a customer-reported issue, sets priority, and triggers Field Service dispatch logic.

**Update Work Order Status**
Marks a work order in progress, on hold, or complete, and logs technician notes.

**Check Parts Availability**
Queries inventory for required parts at the nearest warehouse or truck stock. Often an API Action against an external inventory system.

**Request Parts Transfer**
Initiates a parts transfer request to support an active field job.

**Schedule or Reschedule Job**
Books or adjusts a field service appointment based on technician availability, customer preference, and FSL scheduling optimizer.

---

## HR & Internal Operations

**Answer Policy Question**
Retrieves and summarizes relevant HR policy content grounded in internal documentation via Knowledge vector search. Content freshness is critical — stale policy docs = wrong answers.

**Look Up PTO Balance**
Returns the employee's current PTO accrual, used, and remaining balance from HR system (native Salesforce or API Action to Workday/SuccessFactors).

**Submit PTO Request**
Creates a time-off request record and routes it for manager approval.

**Retrieve Benefits Information**
Surfaces plan details, enrollment windows, and coverage summaries for the employee's benefits elections.

**Initiate Onboarding Task**
Creates or updates an onboarding task record and sends reminders to the new hire or hiring manager.

**Submit IT Request**
Creates an IT service ticket for software access, hardware, or account issues. Routes via Flow to ITSM system.

**Check Expense Policy Compliance**
Validates a proposed expense against current policy rules before submission.

**Submit Expense Report**
Creates an expense report record and routes it through the approval workflow.

---

## Action Design Principles

**Wrap actions in guardrails.** Every action that modifies data (create, update, cancel, refund) should have validation logic — either in the Flow, Apex, or via Topic Instructions — to prevent unintended execution.

**Expose existing Flows first.** Before building new Apex, check if the business logic already exists in a Flow. Action-enabling a Flow is hours of work; rebuilding it in Apex is days.

**Use Prompt Template Actions for generation.** Don't prompt the LLM ad hoc in a Topic Instruction for structured outputs. Prompt Templates are versioned, testable, and governed — use them for any output that will be sent to a customer or logged.

**API Actions need OpenAPI specs.** Invest in well-documented OpenAPI specs for external integrations. The quality of the spec determines how reliably the agent can invoke the API and interpret its responses.

**Test each action independently.** Before assembling a full Topic, test each action in isolation with a range of inputs. This isolates failures during UAT and speeds deployment.
