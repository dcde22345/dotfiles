# Hank Code Review Summary Comment Template

Use this template for the final PR comment after inline findings are posted.

```markdown
## Hank Code Review Summary

Overall score: N/10

### Context reviewed

- PR: [PR title or number]
- Branch: `[branch-name]`
- Ticket/requirement: [ticket ID/link or pasted context]
- Acceptance criteria checked:
  - [criterion 1]
  - [criterion 2]
  - [criterion 3]

### Result

- [Approve | Comment | Request changes]
- [One or two sentences explaining whether the implementation satisfies the ticket context.]

### Strengths

- [What was done well]
- [Good existing pattern followed]
- [Relevant improvement from previous behavior]

### Required changes

- [blocking] [Score: N/10] [Finding summary and link/reference to inline comment]
- [blocking] [Score: N/10] [Finding summary and link/reference to inline comment]

### Important suggestions

- [important] [Score: N/10] [Finding summary and link/reference to inline comment]

### Minor suggestions

- [nit] [Score: N/10] [Finding summary and link/reference to inline comment]
- [suggestion] [Score: N/10] [Finding summary and link/reference to inline comment]

### Infra/DB review

- [DB] [No DB changes found | DB changes reviewed: ...]
- [INFRA] [No infra changes found | Infra changes reviewed: ...]
- Rollout/rollback notes: [safe | risky because ...]

### Security considerations

- [ ] No hardcoded secrets
- [ ] Input validation present
- [ ] Authorization checks in place
- [ ] Tenant/user isolation preserved
- [ ] No SQL/XSS/injection risks introduced
- [ ] Sensitive data not leaked in logs/errors

### Test coverage

- [ ] Unit tests added/updated
- [ ] Integration/API tests added/updated
- [ ] DB migration or query behavior covered
- [ ] Edge cases covered
- [ ] Error cases tested

### Inline comments posted

- Total: N
- Blocking: N
- Important: N
- Minor/question: N
- DB/infra-specific: N

### Verification

- Tests/checks reviewed or run:
  - `[command]` - [passed/failed/not applicable]
- Not run / unavailable:
  - [reason]
```

## Overall score guide

- `0-2/10`: Does not satisfy the ticket, unsafe to deploy, or severe data/security risk.
- `3-4/10`: Major context mismatch or correctness gaps; request changes.
- `5-6/10`: Partially satisfies the ticket, but notable gaps or risks remain.
- `7-8/10`: Satisfies the ticket with minor or moderate follow-ups.
- `9/10`: Strong implementation with only small improvements.
- `10/10`: Fully satisfies context, has strong tests, and infra/db changes are safe, reversible, and documented.

## Compact no-finding version

```markdown
## Hank Code Review Summary

Overall score: N/10

Context reviewed:
- PR: [PR title or number]
- Branch: `[branch-name]`
- Ticket/requirement: [ticket ID/link or pasted context]

Result:
- No actionable inline findings found.
- [One or two sentences explaining why the implementation satisfies the ticket context.]

Infra/DB review:
- [DB] [No DB changes found | DB changes reviewed and no issues found.]
- [INFRA] [No infra changes found | Infra changes reviewed and no issues found.]

Inline comments posted:
- 0

Verification:
- Tests/checks reviewed or run: [commands/results]
- Not run / unavailable: [reason]
```
