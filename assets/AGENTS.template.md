# Agent Instructions

This file is generated from confirmed project docs. It should tell future agents how to work safely and consistently in this project.

## Language And Communication

- Reply to the user in their preferred language:
- Use project terms from `docs/00-project-brief.md`.
- Ask before changing confirmed scope, non-goals, or safety behavior.

## Workspace And Collaboration

- Before code edits, file deletion, bulk formatting, dependency changes, or migrations, check workspace status.
- If target files are already modified, inspect relevant diffs before editing.
- Do not overwrite, revert, or delete user or other-agent changes unless explicitly requested.
- Re-read target files before editing.
- Keep changes scoped to the current task.

Project-specific collaboration notes:
- 

## Source Of Truth

Read these before broad implementation or architecture changes:

- `docs/00-project-brief.md`
- `docs/01-architecture.md`
- `docs/02-delivery-plan.md`

When these docs conflict with code, stop and report the mismatch before making broad changes.

## Scope And Non-Goals

First-version must do:
- 

First-version must not do:
- 

Do not add out-of-scope features unless the user confirms a scope change.

## Architecture And Ownership Boundaries

Module/file ownership rules:
- 

Information, status, and time rules:
- 

External system boundaries:
- 

Fragile areas:
- 

## Safety Rules

Actions needing extra care:
- 

Features off by default:
- 

Duplicate-prevention rules:
- 

Pause, stop, resume, or rollback rules:
- 

If a requested change weakens a confirmed safety rule, explain the impact before implementing.

## Configuration And Secrets

Configuration locations:
- 

Secret/account/key handling:
- 

Defaults that must remain safe:
- 

Never commit real secrets, credentials, tokens, private keys, or production-only local data.

## Testing And Verification

Required checks before final response:
- 

Manual checks when automation is not enough:
- 

High-risk scenarios to test:
- 

If verification cannot run, explain why and describe residual risk.

## Documentation Updates

Update docs when these change:
- Behavior or scope: `docs/00-project-brief.md`
- Architecture, data/time rules, external boundaries, configuration, safety: `docs/01-architecture.md`
- Tests, rollout, handoff, fragile areas: `docs/02-delivery-plan.md`
- Agent workflow rules: `AGENTS.md` and `CLAUDE.md`

## Final Response

Include:

- What changed
- Files changed
- Checks run
- Docs updated
- Remaining risks or assumptions
- Next concrete step if work remains
