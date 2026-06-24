# Architecture Checklist

Use this before implementation or when reviewing an Architecture Gate Summary.

## Gate Output

The Architecture Gate Summary should state:

- Chosen project shape and runtime.
- File/module structure.
- Storage and information rules.
- Status and time rules.
- External boundaries.
- Configuration and secret locations.
- Failure, retry, duplicate, and rollback behavior.
- Logging and visibility.
- Test approach.
- AI inferences and open decisions.

## Structure

- Modules have clear ownership.
- Shared interfaces are explicit.
- Data model matches real workflows.
- State transitions are named and observable.
- Configuration has safe defaults.
- External systems are isolated behind adapters.
- New dependencies have a concrete reason.

## Time And Ordering

- Event time, ingestion time, processing time, and user action time are not confused.
- Historical records cannot accidentally trigger new side effects.
- Polling, pagination, deduplication, and retry semantics are documented.
- Mode/configuration changes cannot replay old actions unless explicitly requested.

## Failure Behavior

- Expected failures have defined behavior.
- Partial success has a recovery path.
- Background tasks can be stopped safely.
- Logs contain enough context to debug decisions.
- Dangerous actions have disable, preview, limit, or rollback behavior when needed.

## UI

- Navigation works at expected viewport sizes.
- Tables and dense views support overflow intentionally.
- Critical controls are discoverable and not hidden behind accidental scrolling.
- Status, loading, success, and error states are defined.
- Success and error messages are visible without excessive noise.

## Maintainability

- Tests cover core behavior and risky boundaries.
- Docs identify source of truth and extension points.
- Fragile areas are named in `docs/02-delivery-plan.md`.
- Future agents can find the relevant docs and constraints.
