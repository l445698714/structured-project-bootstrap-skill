---
name: structured-project-bootstrap
description: Use when starting, restructuring, or formalizing a software project and the user wants a disciplined flow that clarifies intent, confirms scope and risks, generates project docs and agent constraints, confirms architecture, implements code, tests, and updates documentation.
---

# Structured Project Bootstrap

## Purpose

Turn a vague software idea into a confirmed project brief, architecture, delivery plan, agent rules, implementation, verification, and documentation updates.

This skill is process-first. Do not start production implementation before the clarification and confirmation gates unless the user explicitly asks to skip them.

## Core Rule

Default sequence:

1. Ask structured questions.
2. Summarize each pass.
3. Build a Project Confirmation Draft after clarification.
4. Ask the user to correct or confirm.
5. Generate project docs and agent constraints.
6. Confirm architecture.
7. Implement in scoped steps.
8. Verify behavior.
9. Update docs and report the result.

If the user says "just build it" or gives enough detail to proceed, still produce a short intent summary and call out assumptions before implementation.

## Stage 1: Clarify

Ask at most 5 questions per pass. For simple projects, ask only the first 3 questions in each pass unless the answers reveal complexity or risk. Avoid long questionnaires unless the user asks for a full planning pass.

Use the user's language when asking questions. Prefer friendly everyday wording over terms such as workflow, runtime, daemon, data model, source of truth, extensibility, or integration unless the user already uses those terms.

Start with the required first-pass questions from `references/clarification-questions.md`. Do not replace them with a broad generic questionnaire unless the user has already provided those answers.

After the user confirms the first-pass summary, ask the second-pass project-shape questions from `references/clarification-questions.md` to identify project type, entry points, runtime model, UI needs, external systems, and first-version priorities.

After the user confirms the second-pass summary, ask the third-pass information, status, and time questions from `references/clarification-questions.md`. Use plain wording; avoid database-design language when talking to the user.

After the user confirms the third-pass summary, ask the fourth-pass "what if it goes wrong" questions from `references/clarification-questions.md`. Use practical language and map the answers to safety, recovery, duplicate-prevention, and logging needs.

After the user confirms the fourth-pass summary, ask the fifth-pass "how users use it" questions from `references/clarification-questions.md`. Use the answers to shape UI, operational flow, alerts, history, and import/export behavior.

After the user confirms the fifth-pass summary, ask the sixth-pass "what it connects to" questions from `references/clarification-questions.md`. Use the answers to shape integration boundaries, credential handling, failure behavior, and external-call logging.

After the user confirms the sixth-pass summary, ask the seventh-pass "how it runs" questions from `references/clarification-questions.md`. Use the answers to shape deployment, configuration, upgrade, restart, health, cost, and resource decisions.

After the user confirms the seventh-pass summary, ask the eighth-pass "how to know it is done" questions from `references/clarification-questions.md`. Use the answers to shape acceptance, testing, maintenance, and documentation-update rules.

Cover these areas before writing docs:

- Problem: what real problem this project solves.
- Users: who uses it, who operates it, who is affected by failures.
- Workflows: the 1-3 core scenarios that must work first.
- Non-goals: what the project must not do now.
- Risks: money, user data, permissions, irreversible actions, external APIs, legal/compliance, availability, data loss.
- Data and state: key entities, source of truth, lifecycle/state transitions, historical data, migration needs.
- Interfaces: UI, CLI, API, background jobs, notifications, integrations.
- Constraints: tech stack preferences, hosting, cost, performance, privacy, maintainability, deadline.
- Acceptance: what must be true for the first delivery to count as done.

For detailed prompts, read `references/clarification-questions.md`.

## Stage 2: Summarize And Confirm

After each clarification pass, produce a short pass summary and ask the user to correct or confirm before moving to the next pass.

After all needed clarification passes, produce a Project Confirmation Draft. For simple projects, this may be short. For complex or risky projects, include enough detail to prevent later architecture or implementation drift.

Use `assets/project-confirmation-draft.template.md` when a full draft is needed.

The draft must separate:

- User-stated facts: things the user clearly said.
- AI inferences: reasonable conclusions drawn from the answers.
- Open questions: unresolved points that may affect docs, architecture, implementation, safety, or testing.

The Project Confirmation Draft should cover:

- Goal
- Users
- Core things the first version must do
- In scope
- Out of scope
- Project shape and running style
- Information, status, and time rules
- High-risk actions and failure handling
- User operation and UI needs
- External systems
- Delivery and operating needs
- Acceptance criteria
- Testing and maintenance needs
- AI-inferred architecture direction
- Open questions

Then ask the user:

1. Which parts are wrong?
2. What is missing?
3. Which AI inferences do you disagree with?
4. May I generate `docs/`, `AGENTS.md`, and `CLAUDE.md` based on this draft?

Do not proceed to full docs until the user confirms or explicitly allows assumptions.

## Stage 3: Generate Project Docs

After the Project Confirmation Draft is confirmed, create or update:

- `docs/00-project-brief.md`
- `docs/01-architecture.md`
- `docs/02-delivery-plan.md`

Use the templates in `assets/` when creating new files:

- `assets/00-project-brief.template.md`
- `assets/01-architecture.template.md`
- `assets/02-delivery-plan.template.md`

Generate the docs from the confirmed Project Confirmation Draft. Do not re-open broad brainstorming or add new product features while writing docs.

Use this mapping:

- `docs/00-project-brief.md`: why the project exists, who uses it, first-version scope, non-goals, risks, external dependencies at a product level, acceptance criteria, open questions.
- `docs/01-architecture.md`: project shape, module boundaries, data/information rules, status and time rules, external system boundaries, configuration, failure handling, logging, safety, extension points.
- `docs/02-delivery-plan.md`: milestones, implementation order, tests, manual checks, handoff notes, documentation upkeep, fragile areas, remaining risks.

Rules for generated docs:

- Keep the docs concrete. Prefer decisions, constraints, and acceptance checks over generic descriptions.
- Mark AI-inferred architecture or implementation choices as "AI inference" unless the user explicitly confirmed them.
- Keep unresolved points in "Open Questions"; do not hide them as implementation details.
- If a doc section has no confirmed content, write `Not specified yet` rather than inventing detail.
- After generating the docs, summarize the files and ask the user to confirm or correct them before moving to agent constraints or architecture gate.

## Stage 4: Generate Agent Constraints

After the generated docs are confirmed, create or update:

- `AGENTS.md`
- `CLAUDE.md`

Use:

- `assets/AGENTS.template.md`
- `assets/CLAUDE.template.md`

Derive project-specific rules from the confirmed docs. Do not fill these files with generic quality advice only.

Use this mapping:

- From `docs/00-project-brief.md`: user language, first-version scope, non-goals, product-level risks, acceptance criteria.
- From `docs/01-architecture.md`: source-of-truth docs, module boundaries, information/time rules, external system boundaries, safety rules, configuration rules.
- From `docs/02-delivery-plan.md`: required checks, handoff rules, documentation update rules, fragile areas.

Required sections:

- Language and communication rules
- Workspace and collaboration rules
- Project source-of-truth docs
- Scope and non-goals
- Architecture and ownership boundaries
- Safety and risky-operation rules
- Configuration and secret-handling rules
- Testing and verification rules
- Documentation update rules
- Final response requirements

If a rule is an AI inference, mark it as "AI inference" unless the user confirmed it. If the project does not need a category, write `Not applicable for this project` rather than inventing constraints.

After generating `AGENTS.md` and `CLAUDE.md`, summarize the constraints and ask the user to confirm or correct them before moving to the architecture gate.

## Stage 5: Architecture Gate

After agent constraints are confirmed and before implementation, produce an Architecture Gate Summary. For simple projects this may be short; for risky or long-lived projects it must be explicit enough that another agent can implement from it without reinterpreting the product intent.

The Architecture Gate Summary must confirm:

- File/module structure
- Tech stack and dependencies
- Data model and storage
- State transitions and timestamps
- External API boundaries
- UI layout and responsive requirements, if applicable
- Error handling and retry behavior
- Logging and observability
- Test plan
- Rollback or disable path for risky behavior

For detailed checks, read `references/architecture-checklist.md`, `references/risk-checklist.md`, and `references/testing-checklist.md` as needed.

Architecture gate rules:

- Use `docs/00-project-brief.md`, `docs/01-architecture.md`, `docs/02-delivery-plan.md`, `AGENTS.md`, and `CLAUDE.md` as inputs.
- Do not introduce new product scope at this stage.
- Mark AI-inferred implementation choices as "AI inference" unless the user confirmed them.
- If architecture choices conflict with confirmed docs, stop and ask the user to choose.
- Ask the user to confirm or correct the Architecture Gate Summary before implementation.

## Stage 6: Implement

Implement only after the architecture gate is confirmed or the user explicitly authorizes proceeding with assumptions.

Implement in small scoped steps. Follow the local repository instructions first, especially any existing `AGENTS.md`, `CLAUDE.md`, or project docs.

Before editing existing code:

- Check current workspace status.
- Inspect relevant diffs if files are dirty.
- Re-read target files before editing.
- Preserve unrelated user or other-agent changes.

Implementation rules:

- Start from existing project patterns.
- Keep each change tied to a milestone or acceptance item in `docs/02-delivery-plan.md`.
- Do not mix unrelated refactors with feature work.
- Do not weaken safety, duplicate-prevention, configuration, or logging rules without calling it out.
- Update tests as the implementation risk requires.
- If implementation reveals a flaw in the confirmed docs, pause broad work, explain the mismatch, and update the docs after user confirmation.

## Stage 7: Verify And Update Docs

Run the checks promised in `docs/02-delivery-plan.md` and any checks required by `AGENTS.md` or `CLAUDE.md`. If checks cannot be run, explain why.

Update docs when behavior, architecture, configuration, data model, or acceptance criteria changed.

Verification must cover:

- Core successful path.
- Empty, invalid, duplicate, or old-data cases when relevant.
- External-service failure when relevant.
- Safety limits and risky-operation defaults when relevant.
- UI layout, small viewport, loading, success, and error states when relevant.
- Startup, configuration, and handoff steps when relevant.

Documentation update rules:

- Update `docs/00-project-brief.md` when scope, users, non-goals, risks, or acceptance criteria change.
- Update `docs/01-architecture.md` when module structure, data/time rules, external boundaries, configuration, failure handling, logging, or safety rules change.
- Update `docs/02-delivery-plan.md` when milestones, tests, handoff, fragile areas, or remaining risks change.
- Update `AGENTS.md` and `CLAUDE.md` when future-agent workflow or project safety rules change.

Final response must include:

- What was created or changed
- Files changed
- Docs updated
- Validation run, with results
- Validation not run, with reasons
- Remaining risks or assumptions
- Next concrete step if work remains
