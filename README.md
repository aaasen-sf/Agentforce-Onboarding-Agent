# Agentforce Consultant Accelerator

A knowledge base, a scoring AI, and a customer context template — packaged as a code repository for Salesforce PS Consultants running Agentforce discovery, prioritization, and delivery engagements.

Follow the setup and onboarding steps below to go from a blank customer folder to a scored, tiered use case backlog in under 30 minutes.

---

## First Time? Set Up in 3 Steps (~15 min)

If you've never used GitHub or Claude Code before, do this once before the main workflow.

### A — Get the repository from GitHub

1. Go to the repository on GitHub and click the green **Code** button
2. Select **Download ZIP**
3. Unzip the downloaded file — you'll get a folder called `claude-main` (or similar)
4. Move that folder somewhere easy to find, like your Desktop or Documents

> If you're comfortable with Git, you can clone instead: `git clone [repo-url]`

### B — Install Claude Code

1. Install [Node.js](https://nodejs.org) if you don't have it — download the **LTS** version and run the installer (just click through the defaults)
2. Open **Terminal** (Mac: press `Cmd+Space`, type "Terminal", press Enter) or **Command Prompt** (Windows: press `Win+R`, type "cmd", press Enter)
3. Run this command to install Claude Code:
   ```
   npm install -g @anthropic-ai/claude-code
   ```
4. Once installed, navigate to the toolkit folder:
   ```
   cd ~/Desktop/claude-main
   ```
   *(Adjust the path if you saved it somewhere else)*
5. Start Claude Code:
   ```
   claude
   ```
6. Follow the prompts to sign in with your Anthropic account. If you don't have one, create a free account at [claude.ai](https://claude.ai) first.

### C — Open the toolkit

Once Claude Code is running inside the `claude-main` folder, you're ready. Type `/onboarding-agent` at any time to invoke the scoring persona. Continue to the main workflow below.

---

## Prerequisites

- Claude Code (CLI) or Cursor IDE with Claude — see setup above if needed
- Access to this repository
- A new customer to start, or an existing use case backlog to score

---

## Get Started in 4 Steps (~30 minutes)

### Step 1 — Create your customer folder (5 min)

```bash
cp projects/onboarding-agent/templates/customer-context.md customers/your-customer-name/context.md
```

Open the new file. Read the section headers — there are five: V2MOM, Stakeholder Power Map, Technical Landscape, Data Landscape, and AI Governance.

### Step 2 — Fill in the context file (15 min)

Complete all five sections. Each has inline guidance explaining what "specific enough" means.

Use these prompts in Claude Code to fill gaps faster:

**From the internet:**
> *"Search for [Client Name] annual report and recent earnings call. Summarize: their stated strategic direction, key financial pressures, and any Salesforce or AI mentions. Use this to draft the Vision and Obstacles fields."*

**From org62:**
> *"In org62, find the [Client Name] account. Retrieve: owned Salesforce products, open opportunities, recent activity, and any AI or Agentforce notes. Use this to populate the Technical Landscape and validate stakeholder roles."*

The **Data Cloud status** field is required — choose one: `Not in scope` / `Under evaluation` / `Partially implemented` / `Active`. This single field determines which use cases are Phase 1 vs. Phase 3.

### Step 3 — Invoke the scoring persona (2 min)

In Claude Code or Cursor:

```
/onboarding-agent your-customer-name
```

The Directive Architect persona will read your context file and confirm the gate has passed — or tell you exactly what's missing.

If the context file still has placeholder text, the AI will stop and prompt you to complete it before proceeding.

### Step 4 — Score your backlog (5 min)

Paste a use case backlog — plain list, CSV, or Excel file. The persona will:

1. Parse it into a structured table
2. Score every item on 5 dimensions (0–10 total)
3. Output tiered verdicts: High Priority / Medium / Deprioritize / Not Ready
4. Auto-generate Discovery Blueprints for every High Priority use case

If you don't have a backlog yet, ask:
> *"Based on this customer's context and the Agentforce agent types, suggest the 10 most likely use cases."*

---

## Repository Map

| Path | What it contains |
|------|-----------------|
| `docs/` | Six Agentforce reference docs — agent types, topics, actions, Data Cloud grounding, Einstein Trust Layer, strategy frameworks. The AI reads these as context before every response. |
| `projects/onboarding-agent/CLAUDE.md` | The Directive Architect persona — scoring engine, Discovery Blueprint format, interaction protocol. Core IP of this toolkit. |
| `projects/onboarding-agent/templates/customer-context.md` | Blank V2MOM + Stakeholder Map + Technical Landscape template. Copy this to start a new customer. |
| `customers/` | One folder per customer engagement. Each contains a `context.md` and any artifacts built during the engagement. |
| `distribution/` | The formal submission document, demo script, and new engagement checklist. |

---

## What to Expect from the AI

**What the Directive Architect persona will refuse to do:**
- Score use cases before reading a completed context file
- Make claims about Agentforce technical limits without verifying current release notes
- Recommend custom code without a pros/cons matrix

**What it generates automatically:**
- Structured scoring tables with per-dimension rationale for every use case
- A Discovery Blueprint (business questions, technical gotchas, dev-ready checklist) for every High Priority use case
- A parsed, structured table from any CSV or Excel backlog before scoring begins

**Output format:** Consistent markdown tables with tier names (`High Priority`, `Medium`, `Deprioritize`, `Not Ready`) and one-sentence verdicts. Every consultant on your team using this toolkit produces the same format.

---

## Extending the Toolkit

**Adding a new customer:** Follow the 4-step process above.

**Adding to the knowledge base:** Drop new `.md` files into `docs/` and reference them in the knowledge base table in `projects/onboarding-agent/CLAUDE.md`. The AI will pick them up automatically.

**Filling in the stubs:** `docs/case_studies.md` and `docs/strategy_frameworks.md` are in-progress templates. As engagements complete, add case study patterns and validated ROI frameworks there — they compound across all future work.

**Contributing a new use case pattern:** Add it to `docs/case_studies.md` with: scenario, agent type used, key actions, Data Cloud dependency, and lessons learned. Keep it format-consistent with existing entries.
