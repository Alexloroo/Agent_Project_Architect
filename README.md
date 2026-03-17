# Agent_Project_Architect

An AI system that turns a raw product idea into a structured project brief, an architecture draft, and a final engineering `README.md`.

---

## 1. What this project does

`Agent_Project_Architect` implements a multi-stage pipeline with dedicated LLM roles:

- `Interviewer / Analyst` — collects requirements and business context.
- `Sufficiency Checker / Critic` — validates completeness and consistency of input data.
- `Architect / Synthesizer` — creates architecture options and trade-offs.
- `README Generator` — produces the final markdown document.

The system also supports **two separate modes**:

1. `Greenfield Mode` — project design from scratch (discovery + architecture).
2. `Feature Extension Mode` — adding a new feature to an existing project without breaking the current architecture.

---

## 2. Core idea

The source of truth is a **structured object** `project_brief` (JSON), not free-form chat history.

Why this matters:

1. Fewer hallucinations.
2. Transparent sufficiency checks.
3. Repeatable architecture and `README` generation.
4. Easy versioning and decision auditing.

---

## 3. Pipeline logic

```text
User Input
	↓
Collector Agent
	↓
Structured Project Brief (JSON)
	↓
Sufficiency Checker
	├─ if insufficient → Question Planner → User answers → brief enrichment → (loop)
	└─ if sufficient   → Architect Agent
													↓
								Architecture Draft
													↓
								README Generator
													↓
												README.md
```

The process is iterative: the system returns to clarification questions until `is_sufficient == true`.

---

## 4. Minimal data model (`project_brief`)

```json
{
	"project_name": "TaskFlow",
	"goal": "Task management system for small business",
	"problem": "Teams manage tasks in spreadsheets and lose deadline control",
	"target_users": ["managers", "executors", "administrators"],
	"platforms": ["web", "mobile_web"],
	"core_features": [
		"registration and login",
		"project creation",
		"tasks and statuses",
		"assignee assignment",
		"notifications"
	],
	"non_functional_requirements": {
		"expected_users": "up to 10k MAU",
		"availability": "99.9%",
		"security": "RBAC, audit log",
		"performance": "API < 300ms"
	},
	"integrations": ["email", "telegram bot"],
	"constraints": {
		"budget": "small",
		"deadline": "3 months",
		"team": "2 backend, 1 frontend"
	},
	"unknowns": [
		"is real-time required",
		"is multitenancy required",
		"is offline mode required"
	]
}
```

---

## 5. Validator contract (`Sufficiency Checker`)

Input: `project_brief`.

Output: strict JSON report.

```json
{
	"is_sufficient": false,
	"missing_critical": [
		"expected traffic is unknown",
		"authentication type is unknown",
		"multitenancy requirement is unclear"
	],
	"missing_optional": ["preferred cloud provider is not defined"],
	"contradictions": [],
	"next_questions": [
		"How many active users are expected per day?",
		"Do you need separate organizations/tenants in one system?",
		"Which login method is required: email/password, OAuth, or SSO?"
	]
}
```

Orchestration rule:

- if `is_sufficient = false` → ask 3–5 most critical questions;
- if `is_sufficient = true` → move to architecture design.

---

## 6. System modules

### 6.1 `collector`
- Collects project context from the user.
- Updates `project_brief` without inventing facts.

### 6.2 `validator`
- Checks completeness, risks, and contradictions.
- Returns `missing_*`, `contradictions`, and `next_questions`.

### 6.3 `question_planner`
- Prioritizes questions.
- Limits batch size (usually 3–5).

### 6.4 `architect`
- Produces 1 primary architecture option + 1–2 alternatives.
- Explicitly documents trade-offs and assumptions.

### 6.5 `readme_writer`
- Builds the final engineering document without fluff.

### 6.6 `memory/store`
- Stores conversation history, brief versions, decisions, and artifacts.

### 6.7 `tech_intelligence`
- Parses news communities, vendor blogs, changelogs, and release notes for technologies.
- Normalizes and deduplicates signals (new technologies, major updates, deprecations).
- Writes facts into a shared knowledge database for stack-selection justification.

### 6.8 `stack_reasoner`
- Uses `project_brief` + the technology signal database.
- For each selected tool, explains: **why selected**, **alternatives**, and **risks**.
- Delivers context-aware, justified stack decisions instead of a plain list.

### 6.9 `existing_project_analyzer`
- Accepts current-system context: existing stack, architecture, constraints, and implemented integrations.
- Performs impact analysis of a new feature across modules, APIs, databases, queues, and deployment processes.
- Produces an implementation plan focused on backward compatibility and regression minimization.

### 6.10 `feature_readme_writer`
- Generates a dedicated `README` for a new feature inside an existing product.
- Captures: current state, changes introduced, unchanged areas, and rollback approach.
- Adds sections for migrations, rollout plan, compatibility tests, and risks.

---

## 7. Recommended structure of the final client project README

1. Overview
2. Scope (MVP / Out of scope)
3. Requirements
	 - Functional
	 - Non-functional
4. Assumptions and Constraints
5. Proposed Architecture
	 - High-level
	 - Components
	 - Data Flow
	 - Integrations
6. Tech Stack
7. Data Model
8. API Design
9. Security
10. Scalability and Reliability
11. Development Plan
12. Risks
13. Open Questions

---

## 8. Pipeline state (example)

```json
{
	"stage": "discovery",
	"brief": {},
	"conversation_summary": [],
	"tech_signals": [],
	"tech_knowledge_snapshot": null,
	"open_questions": [],
	"decisions": [],
	"architecture_draft": null,
	"readme_path": null
}
```

This structure captures the full idea lifecycle: from first input to final document.

---

## 9. MVP implementation plan

### Step 1 — Discovery
Free-form user input → transformation into `project_brief.json`.

### Step 2 — Validation
`validator` checks sufficiency and returns:
- critical gaps;
- optional gaps;
- contradictions;
- next question batch (3–5).

### Step 3 — Architecture
After critical gaps are resolved, `architect` generates an architecture draft:
- primary option;
- 1–2 alternatives;
- explicit trade-offs.

### Step 4 — Tech Intelligence Sync
The system updates the shared knowledge database:
- parses new materials about technologies;
- tracks updates in existing technologies (breaking changes, EOL, sharp maturity shifts);
- maps technology facts to project criteria.

### Step 5 — README Generation
`readme_writer` builds the final `README.md` from `brief + architecture`.

A dedicated section “Why this stack was selected” includes:
- selection criteria;
- signal sources from the knowledge database;
- comparison with alternatives.

### Separate scenario — Feature Extension Mode
When a product already exists (for example, an existing WhatsApp integration), the agent follows a different flow:

1. Collect current-system context (`existing_architecture_brief`):
	- what is already implemented;
	- which stack is in use;
	- which SLA/constraints apply;
	- which areas are most critical for backward compatibility.
2. Analyze new-feature impact:
	- which components are affected;
	- which API contracts may change;
	- where feature flags or canary rollout are required.
3. Generate a dedicated feature `README`:
	- feature goal;
	- architecture changes;
	- migration plan;
	- “do not break existing behavior” test plan;
	- rollout/rollback steps.

In this mode, the primary objective is not greenfield idea discovery, but safe evolution of an existing architecture.

---


## 10. Key risks and anti-patterns

1. **LLM hallucinations** → mitigated via strict structured brief.
2. **Too many questions to the user** → mitigated via critical batches of 3–5.
3. **MVP overengineering** → mitigated via mandatory architecture critic.
4. **Looks good but not useful** → generate from structure, not raw chat.

---

## 11. Orchestration pseudocode

```python
state = {
	"brief": {},
	"open_questions": [],
	"answers": [],
	"architecture": None,
	"readme": None
}

while True:
	state["brief"] = collector.update_brief(user_input, state["brief"])
	review = checker.check(state["brief"])

	if not review["is_sufficient"]:
		questions = review["next_questions"][:5]
		user_input = ask_user(questions)
		continue

	state["architecture"] = architect.generate(state["brief"])
	state["readme"] = writer.generate(state["brief"], state["architecture"])
	break
```

---


## 12. What can be added in the next version

- JSON Schema for `project_brief`.
- Explicit prompt templates for `Analyst`, `Critic`, `Architect`, and `Writer`.
- Artifact versioning (`brief_v1`, `brief_v2`, ...).
- `Architecture Critic` and `README Quality Checker` as dedicated control stages.
- CLI/HTTP orchestrator mode.
- Scheduler for periodic technology-base updates (cron/event-driven).
- Source relevance scoring model (source weight, freshness, trust).
- Repository connection for automatic existing-project analysis (future: GitHub URL → extract stack, structure, and contracts).
- Automatic `Feature Impact Report` generation before releasing a feature `README`.

---

## 13. Idea: technology intelligence for informed stack selection

To avoid simply listing trendy tools, the system introduces a technology intelligence loop:

1. Collect data from news communities and domain-specific sources.
2. Detect new technologies and updates to existing ones.
3. Store and refresh facts in a shared knowledge database.
4. Use that database when selecting stack for a specific `project_brief`.

Result: the final `README.md` contains not just a “technology list,” but a justified decision based on market relevance, solution maturity, and implementation risks.

---

## 14. Separate feature: evolving an existing project

### Why
For existing products (including integration scenarios like WhatsApp), the agent needs a dedicated operating mode. Priorities differ from greenfield design:

1. Do not break the current system.
2. Preserve contract compatibility.
3. Introduce new features with minimal risk.

### Inputs
- current architecture and stack;
- description of existing integrations;
- new feature requirement;
- release constraints, SLA, security/compliance.

### Output artifact
A dedicated feature `README` that includes:
- current architecture baseline;
- target changes;
- impact analysis;
- implementation and migration plan;
- regression testing;
- rollback strategy.

### Future development
Planned mode: the agent analyzes a project directly from a repository (e.g., GitHub), automatically extracts stack and architectural dependencies, then prepares a feature `README` based on the real codebase state.

---
