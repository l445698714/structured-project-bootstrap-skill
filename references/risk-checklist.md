# Risk Checklist

Use this checklist when the project can affect real users, real money, data integrity, permissions, public output, production systems, or external services.

## Risk Types

- Financial actions
- Irreversible writes or deletes
- Personal or sensitive data
- Credentials and secrets
- External API side effects
- Public communication or posting
- Background jobs and retries
- Historical data replay
- Race conditions and duplicate processing
- Permissions and privilege escalation
- Legal, compliance, or policy constraints

## Required Controls

- Safe default state
- Dry-run or preview mode when useful
- Explicit enablement for risky behavior
- Limits and caps
- Idempotency keys or duplicate prevention
- Event-time and processing-time clarity
- Audit logs
- Clear suppression or skip reasons
- Manual override or disable path
- Rollback or recovery plan
- Clear user-visible mode/environment status
- Secrets kept out of source control

## Questions To Answer

- What is the worst plausible mistake?
- Can the system repeat an old action accidentally?
- Can a retry create duplicates?
- Can stale data look new?
- Can changing configuration cause historical actions to execute?
- Can a user misunderstand current mode or environment?
- What evidence will be available after a failure?
- What can be stopped immediately?
- What must never run without explicit user enablement?

## Implementation Review

Before coding risky behavior, confirm:

- Risky operations are named in `AGENTS.md`.
- Defaults are safe.
- Duplicate prevention is designed before side effects are implemented.
- Logging/audit records are defined before external actions are implemented.
- Tests include old data, duplicate data, failed external services, and mode changes when relevant.
