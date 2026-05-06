# Agentforce Einstein Trust Layer

The Einstein Trust Layer is Salesforce's enterprise AI safety and governance framework — a set of controls that sit between your data, your agents, and the underlying LLM. It ensures that AI-powered features operate within security, privacy, and compliance boundaries without requiring custom engineering for each deployment.

Every Agentforce agent interaction passes through the Trust Layer. It is not optional and cannot be bypassed.

---

## Architecture Overview

```
Agent Prompt (assembled from conversation + grounding data)
        ↓
PII Masking  ← replaces sensitive fields with tokens before LLM sees prompt
        ↓
Prompt Injection Defense  ← screens for adversarial inputs
        ↓
LLM Gateway  ← routes to selected external LLM provider over Salesforce infrastructure
        ↓
LLM Response
        ↓
Toxicity Screening  ← blocks harmful or policy-violating outputs
        ↓
PII Unmasking  ← re-injects real values into the response before delivery
        ↓
Audit Logging  ← full prompt + response + data sources logged to Salesforce
        ↓
End User
```

---

## Security

**Zero Data Retention by Default**
Prompts and completions sent to the LLM are never stored or used to train foundation models. Salesforce contractually enforces this with all LLM partners. Data flows in, a response comes back, and nothing is retained on the model provider's side.

**Secure Data Retrieval**
All data retrieved from Salesforce CRM, Data Cloud, or external systems to ground an agent passes through Salesforce's access control layer before entering a prompt. The agent cannot access data that the integration user running it doesn't have permission to see — standard Salesforce permission sets and field-level security apply.

**Prompt Injection Defense**
The Trust Layer includes guardrails to detect and neutralize prompt injection attempts — malicious inputs designed to override agent instructions or extract data outside the intended scope. This is especially important for customer-facing deployments where end users directly input text.

**Toxicity Detection**
Both inputs and outputs are screened for harmful, offensive, or policy-violating content. Responses that fail toxicity checks are blocked before reaching the end user.

**LLM Gateway**
The Trust Layer acts as a controlled gateway to external LLM providers. All traffic routes through Salesforce infrastructure — there is no direct connection between your org data and an external model. Supported LLM providers include OpenAI, Anthropic, Azure OpenAI, Google (Vertex AI), Cohere, and others via the Bring Your Own LLM (BYOLLM) capability. Provider selection is configurable per org.

---

## Data Masking

**Dynamic PII Masking**
Before a prompt is sent to the LLM, the Trust Layer scans for and masks sensitive data fields — names, email addresses, phone numbers, SSNs, financial data, medical record numbers, and other PII. The LLM processes masked tokens and never sees raw personally identifiable information.

**De-identification on Grounded Data**
When Data Cloud profile data or CRM records are retrieved to ground a response, configurable masking rules determine which fields are redacted, pseudonymized, or passed through. This is defined at the org and field level — not hardcoded.

**Unmasking for Display**
After the LLM generates its response using masked tokens, the Trust Layer replaces the masked values with the real data before presenting the response to the end user. The user sees a personalized, accurate response — the LLM never saw the raw data.

**Custom Masking Rules**
Admins can define field-level masking policies beyond the default PII patterns — useful for industry-specific sensitive data like medical record numbers, account numbers, proprietary identifiers, or any field your security team designates as sensitive.

---

## Audit Trail

**Prompt & Response Logging**
Every agent interaction — the full prompt context sent to the LLM and the response returned — is logged in Salesforce. Logs include: user identity, timestamp, agent and topic invoked, data retrieved, masked fields, LLM provider used, and the final response delivered.

**Data Access Logging**
Any Data Cloud query, Knowledge retrieval, or CRM record access triggered during an agent session is logged as part of the interaction record — providing a complete chain of custody for every piece of data that informed a response.

**Audit Event Streaming**
Trust Layer events can be streamed to external SIEM tools (Splunk, Sumo Logic, Microsoft Sentinel, etc.) via Salesforce's Real-Time Event Monitoring. This enables centralized audit, alerting, and incident response outside of Salesforce.

**Explainability Records**
For regulated use cases, the audit log captures which grounding sources (Knowledge articles, Data Cloud objects, CRM fields) contributed to each response — supporting explainability requirements in financial services, healthcare, and other regulated industries.

**Retention Policies**
Audit logs are subject to configurable retention policies aligned to organizational and regulatory requirements. Logs can be exported and archived to external storage for long-term compliance holds.

---

## Compliance Considerations

**GDPR & CCPA**
The zero data retention policy and PII masking architecture directly support right-to-erasure and data minimization requirements. No personal data is retained by LLM providers, and PII never leaves Salesforce infrastructure in unmasked form. Data residency configuration supports EU-based processing requirements.

**HIPAA**
For healthcare deployments, Salesforce offers a HIPAA-eligible configuration of Agentforce. PHI masking rules, BAA coverage, and access controls must be explicitly configured and validated before go-live. Data Cloud grounding of clinical or claims data requires additional governance review. Do not assume a standard Agentforce deployment is HIPAA-compliant — it requires explicit configuration.

**Financial Services (SOX, FINRA, MiFID II)**
The full audit trail — including prompt context, grounding sources, and response — supports supervisory review requirements. Interaction logs can be preserved as records of AI-assisted advice or recommendations, supporting regulatory examination readiness. For investment advice or lending contexts, confirm with counsel whether AI-generated recommendations require additional disclosure.

**AI Governance & Model Risk Management (MRM)**
For orgs subject to model risk management frameworks (e.g., SR 11-7 in banking), the Trust Layer provides the logging and explainability infrastructure needed to document agent behavior, validate outputs, and demonstrate human oversight. Custom agents built in Agent Builder should be documented as AI models subject to the org's MRM policy, including periodic validation and performance monitoring.

**Data Residency**
Salesforce supports data residency configurations that keep prompt and response processing within specific geographic boundaries (US, EU, APAC). For orgs with EU data residency requirements or data sovereignty mandates, verify that the LLM Gateway routing is configured to comply before deploying agents that process personal data.

**Consent & Purpose Limitation**
Data Cloud grounding surfaces data collected for specific purposes. Before using behavioral, transactional, or third-party data to ground agent responses, confirm that the original consent and data use agreements permit AI-driven processing. This is especially important for data acquired via third-party enrichment or data sharing agreements.

---

## Configuration Checklist (Pre-Go-Live)

| Item | Owner | Notes |
|------|-------|-------|
| PII masking rules configured and validated | Admin + Security | Test with real field patterns in UAT |
| Custom masking rules for industry-specific fields | Admin + Compliance | Beyond default PII patterns |
| Integration user permissions scoped correctly | Admin | Least-privilege principle |
| LLM provider selected and contractually reviewed | Legal + Security | Confirm data processing agreements |
| Audit log retention period configured | Admin + Legal | Match to regulatory requirements |
| SIEM streaming enabled (if required) | IT / SecOps | Real-Time Event Monitoring setup |
| Data residency routing confirmed | Admin + Security | Critical for EU/APAC data |
| HIPAA BAA in place (healthcare only) | Legal | Cannot go live without this |
| Prompt injection test cases executed | QA | Test adversarial inputs in UAT |
| Toxicity filter thresholds reviewed | Admin | Defaults may need tuning for industry |

---

## Strategic Takeaways for Practitioners

**The Trust Layer is a pre-sales accelerator.**
In regulated industries, security and compliance reviews are often the longest part of an AI procurement cycle. Being able to point to built-in zero-retention, PII masking, full audit logging, and SOC 2 / ISO 27001 compliance removes months of friction from the procurement process.

**Configure, don't assume.**
The Trust Layer provides the infrastructure — but masking rules, field-level permissions, audit retention policies, and data residency must be deliberately configured. A default install is not the same as a compliant install.

**Governance ownership must be defined before go-live.**
Identify who owns the Trust Layer configuration: typically a combination of Salesforce admin, security/compliance team, and data governance lead. Ambiguity here creates risk at audit time.

**The audit trail is a product feature, not just a compliance artifact.**
Position interaction logs as a tool for agent improvement — reviewing logs to identify misrouted Topics, low-quality grounding retrievals, or escalation patterns that signal gaps in agent design. The log is also the foundation for demonstrating ROI to stakeholders.

**BYOLLM gives flexibility, not freedom.**
If a customer wants to use a specific LLM provider (e.g., their enterprise Azure OpenAI instance), the Bring Your Own LLM capability supports this. However, all Trust Layer controls still apply — the Gateway, masking, and audit logging wrap the BYOLLM provider the same way they wrap Salesforce's default providers.
