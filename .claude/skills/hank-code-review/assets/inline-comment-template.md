# Hank Code Review Inline Comment Template

Use this template only for actionable, line-specific PR findings.

```markdown
[Score: N/10] [blocking|important|nit|suggestion|question] [DB|INFRA|DB][INFRA optional] Short title

Issue:
[Describe the concrete problem in this line/hunk.]

Context fit:
[Explain why this does or does not satisfy the ticket requirement or acceptance criteria.]

Impact:
[Describe the correctness, data, infra, security, performance, or user-facing risk.]

Suggested fix:
[Give the smallest practical change that would resolve the issue.]
```

## Severity examples

### Blocking

```markdown
[Score: 2/10] [blocking] [DB] Migration is not backward-compatible

Issue:
This migration drops `old_column` while the current service code can still read
from it during a rolling deploy.

Context fit:
The ticket requires a safe production rollout, but this change can break mixed
old/new application versions.

Impact:
Requests served by old pods may fail after the migration is applied.

Suggested fix:
Use a two-step migration: add the new column and dual-write first, then remove
the old column in a follow-up PR after all readers are migrated.
```

### Important

```markdown
[Score: 4/10] [important] Acceptance criteria missing error-state coverage

Issue:
The implementation handles the happy path, but the ticket also requires a clear
message when the upstream service rejects the request.

Context fit:
This misses one acceptance criterion, so the feature can appear broken for a
supported failure mode.

Impact:
Users will see a generic failure and support/debugging will be harder.

Suggested fix:
Map the upstream rejection into the expected domain error and add a focused test.
```

### Infra

```markdown
[Score: 5/10] [important] [INFRA] New environment variable is not documented

Issue:
The code reads `FEATURE_WORKER_URL`, but the deployment config and example env
files do not define it.

Context fit:
The ticket adds worker-backed behavior, but the PR is missing the deploy-time
wiring needed for that behavior to run outside local development.

Impact:
Production or staging deploys can fail at runtime due to missing config.

Suggested fix:
Add the env var to the appropriate deployment config, document the expected
value, and confirm whether a secret manager entry is required.
```

### Minor

```markdown
[Score: 8/10] [nit] Error message should include the domain identifier

Issue:
The log message reports that the sync failed, but omits the entity ID.

Context fit:
The ticket does not require this, but the changed workflow will be harder to
operate when a single entity fails.

Impact:
Debugging production failures will require extra tracing.

Suggested fix:
Include the relevant domain ID in the structured log fields.
```

### Question

```markdown
[Score: 6/10] [question] Should this path require admin permission?

Issue:
The new endpoint accepts the request with any authenticated user.

Context fit:
The ticket says this is an operator action, but does not explicitly define the
permission boundary.

Impact:
If this is intended for admins only, the current check is too broad.

Suggested fix:
Please confirm the intended role. If it is admin-only, gate this path with the
existing admin permission helper and add a negative authorization test.
```

## Local score guide

- `0-2/10`: Blocking. Severe context miss, data loss, security exposure, or unsafe deploy.
- `3-4/10`: Major issue. Should not merge before this is fixed.
- `5-6/10`: Moderate issue. Feature may work, but risk or context mismatch remains.
- `7-8/10`: Minor issue. Useful fix, usually not merge-blocking.
- `9-10/10`: Non-blocking observation or specific praise. Use sparingly.
