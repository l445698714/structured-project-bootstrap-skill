# Testing Checklist

Choose checks based on project risk and scope.

## Test Selection Rule

Use `docs/02-delivery-plan.md` as the source of truth. Add broader checks when implementation touches shared behavior, risky side effects, data/time rules, configuration, external systems, or user-facing workflows.

## Unit Tests

- Pure business rules
- State transitions
- Data parsing and validation
- Boundary conditions
- Error classification
- Duplicate-prevention rules
- Old-vs-new rules

## Integration Tests

- Storage reads/writes
- API adapters with mocked responses
- Job scheduling and retries
- Import/export flows
- Configuration loading
- External side-effect boundaries
- Migration or compatibility flows when relevant

## UI Tests

- Primary workflows
- Small viewport layout
- Table overflow and scrolling
- Loading, empty, success, and error states
- Persistence of important UI state across refresh
- Critical controls visible at expected sizes
- Messages fit and do not overlap important content

## Risk Scenario Tests

- Historical data should not trigger new side effects unless explicitly requested.
- Duplicate events should not duplicate side effects.
- Mode changes should not replay old actions.
- External API failure should produce a visible and logged result.
- Dangerous actions should respect caps, confirmations, or disabled defaults.
- Configuration changes should not silently trigger old actions.
- Crash/restart behavior should match the architecture docs when relevant.

## Documentation Checks

- Generated docs match implemented behavior.
- `AGENTS.md` and `CLAUDE.md` still match project safety rules.
- Handoff instructions mention required configuration and startup steps.

## Final Verification Record

Capture:

- Command or manual step
- Result
- Known skipped checks
- Residual risk
- Files or docs updated because of verification findings
