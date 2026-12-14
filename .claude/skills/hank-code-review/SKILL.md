---
name: hank-code-review
description: Review a pull request with Hank's ticket-context rubric: use codebase-memory MCP and ast-grep for code understanding, discover the branch ticket, validate implementation against context, flag infra/db changes, leave scored inline PR comments, and post an overall 0-10 score summary.
---

# Hank Code Review

Use this skill when the user asks for `hank-code-review`, wants a PR reviewed
against its ticket/context, asks for scored review comments, or asks to review a
branch/PR under Hank's workflow.

This is a review-only skill. Do not edit product code unless the user explicitly
switches from review to implementation.

## Required outcome

1. Identify the PR/branch and read the corresponding ticket or requirement.
2. Verify whether the code logic satisfies that context.
3. Pay special attention to infra and database changes, and label them clearly.
4. Leave inline PR comments for actionable findings. Every inline comment must
   include a local score from `0/10` to `10/10`.
5. Leave a final PR summary comment with the overall score from `0/10` to
   `10/10`.

## Review templates

Use the templates in this skill's `assets/` directory when composing PR
comments:

- `assets/inline-comment-template.md` for every line-specific inline comment.
- `assets/summary-comment-template.md` for the final PR summary comment.

The templates are starting points, not text to paste mechanically. Keep every
comment concrete to the PR, ticket context, and changed line.

## Required review toolchain

Before starting the review, confirm these tools are available:

1. Codebase Memory MCP for repository-wide structural understanding.
2. `ast-grep` for syntax-aware local tracing and focused pattern checks.

### Codebase Memory MCP

Prefer codebase-memory MCP over text search when building an understanding of
the repository and change impact.

Use these MCP tools when available:

- `mcp__codebase-memory-mcp__list_projects`
- `mcp__codebase-memory-mcp__index_repository`
- `mcp__codebase-memory-mcp__index_status`
- `mcp__codebase-memory-mcp__detect_changes`
- `mcp__codebase-memory-mcp__search_graph`
- `mcp__codebase-memory-mcp__trace_path`
- `mcp__codebase-memory-mcp__get_code_snippet`
- `mcp__codebase-memory-mcp__search_code`

Workflow:

1. Use `list_projects` to check whether the repository is already indexed.
2. If the current project is missing or stale, run `index_repository` before
   reviewing.
3. Use `index_status` to confirm indexing completed.
4. Use `detect_changes` to map the PR diff to affected symbols.
5. Use `search_graph`, `trace_path`, and `get_code_snippet` to understand
   callers, callees, entry points, and cross-module impact.
6. Use `search_code` only when graph-level queries are not enough.

If codebase-memory MCP tools are unavailable in the session, run the setup skill
scan:

```bash
python3 /Users/hank.tsai/Desktop/dotfiles/.claude/skills/setup/scripts/scan.py --project "$(pwd)"
```

Report whether `codebase-memory-mcp` is configured. If it is missing, ask the
user whether they want to install/configure it before continuing. Do not perform
installation or configuration without explicit approval.

### ast-grep

Use `ast-grep` for detailed syntax-aware tracing after the codebase-memory pass.
Accept either `ast-grep` or `sg` as the executable.

Availability check:

```bash
command -v ast-grep || command -v sg
```

Use ast-grep to:

- Find call sites and references with AST patterns instead of raw text matches.
- Trace renamed or wrapped functions/classes/components in changed files.
- Check framework-specific patterns that text search can over-match.
- Inspect DB/infra-sensitive constructs such as raw SQL, transactions,
  environment-variable access, secret usage, background jobs, and migration APIs.

Example commands:

```bash
ast-grep --pattern 'await $FUNC($$$ARGS)' --lang ts path/to/file.ts
ast-grep --pattern '$OBJ.$METHOD($$$ARGS)' --lang ts src
sg --pattern '$MODEL.findMany($$$ARGS)' --lang ts src
```

If neither `ast-grep` nor `sg` is available, run the setup skill scan to confirm
MCP status, then ask the user whether to install `ast-grep` with Homebrew before
continuing with syntax-aware tracing. The confirmation prompt should name the
exact command:

```bash
brew install ast-grep
```

Only after the user explicitly confirms, run `brew install ast-grep`, then repeat
the availability check. Do not install it, use another package manager, or
continue with syntax-aware tracing without explicit user approval.

## Start with repository instructions

Before reviewing code:

1. Check whether `AGENTS.md` exists at the repository root.
2. If it exists, read it fully and follow it.
3. If it references additional guideline files, read those before reviewing.

## Step 1 - Identify PR, branch, base, and diff

Determine the target PR from the user's message, current branch, or available PR
tooling.

Preferred local checks:

```bash
git branch --show-current
git status --short
git remote -v
```

For GitHub repositories, prefer `gh` when available:

```bash
gh pr view --json number,title,body,url,headRefName,baseRefName,headRefOid,author
gh pr diff --patch
```

If the current directory is not a git repository, or the PR cannot be inferred,
ask the user for the repository/worktree path or PR URL before continuing.

## Step 2 - Read the branch ticket or requirement context

Extract candidate ticket identifiers from, in this order:

1. Current branch name.
2. PR title.
3. PR body.
4. Commit messages.

Support Hank's branch convention:

```text
feat/{project-identifier}-{sequence_id}-{short-slug}
```

Example:

```text
feat/yhgame-45-cdkey-security-phase1
```

Also support common issue keys such as `ABC-123`, `YH-123`, `#123`, or ticket
URLs.

After finding a candidate ticket, read enough source context to review against
the actual requirement:

- Use available issue tracker tools first, such as Plane, Jira, GitHub Issues,
  or the connector/tool explicitly available in the session.
- Read the full ticket description, acceptance criteria, linked documents,
  comments, and relevant status.
- If the ticket references specs or design docs, open those too.
- If multiple ticket candidates exist, choose the one that matches the PR title
  and changed files best; if still ambiguous, ask the user.

If no ticket ID or requirement context can be found, stop and ask the user how
to proceed. Ask for one of these:

1. The ticket ID/link.
2. A pasted requirement or acceptance criteria.
3. Permission to review as implementation-only with no product context.

Do not post scored PR comments until enough context exists to judge whether the
implementation satisfies the request.

## Step 3 - Validate implementation against context

Summarize the ticket context privately before reviewing findings:

- User problem or goal.
- Required behavior.
- Acceptance criteria.
- Explicit non-goals or constraints.
- Migration/deployment expectations.

Then review whether the diff satisfies that context:

- Does the implementation cover every acceptance criterion?
- Are edge cases, permissions, validation, error states, and empty states handled?
- Are API contracts, service behavior, UI behavior, and tests aligned?
- Does the code introduce regressions in adjacent workflows?
- Is the implementation layered correctly for the repository's architecture?
- Are tests meaningful for the changed behavior?

Use code navigation, test output, and local project conventions as evidence.
Avoid style-only comments unless they materially affect correctness,
maintainability, or user-facing behavior.

## Step 4 - Special handling for infra and DB changes

Explicitly inspect and label any infrastructure or database-related code.

Treat these as `DB`:

- Migrations, schema files, SQL, ORM models, generated schema clients, seeds.
- Indexes, constraints, RLS/policies, triggers, stored procedures.
- Transaction logic, data backfills, data deletion, multi-tenant filtering.
- Database connection pooling, query performance, locking, retries.

Treat these as `INFRA`:

- CI/CD, Docker, Kubernetes, Terraform, cloud resources, deployment scripts.
- Environment variables, secrets wiring, runtime config, feature flags.
- Queues, cron jobs, workers, caches, storage buckets, CDN/proxy config.
- Observability, alerts, logging pipelines, rate limiting, networking.

For every infra/db finding, prefix the inline comment title/body with:

```text
[DB]
[INFRA]
[DB][INFRA]
```

Specially check:

- Backward compatibility and deployment order.
- Rollback safety.
- Data integrity and destructive changes.
- Zero-downtime migration concerns.
- Missing indexes or overly broad queries.
- Transaction boundaries and concurrency.
- Tenant/user isolation.
- Secret exposure or unsafe defaults.

## Step 5 - Score each inline comment

Every inline PR comment must include a local score.

Use this format:

```text
[Score: N/10] [DB] Short finding title

Explain the concrete issue, why it matters for the ticket/context, and what
change would resolve it.
```

Scoring meaning for inline comments:

- `0-2/10`: Blocking. The hunk can cause data loss, security exposure, severe
  regression, or misses the core requirement.
- `3-4/10`: Major issue. The PR should not merge without addressing it.
- `5-6/10`: Moderate issue. The feature may work, but risk or context mismatch
  remains.
- `7-8/10`: Minor issue. Worth fixing, but not usually merge-blocking.
- `9-10/10`: Non-blocking observation or praise with a concrete reason. Use
  sparingly; avoid posting noise.

Only leave inline comments for actionable, line-specific findings. If a finding
is not line-specific, include it in the final summary comment instead.

## Step 6 - Post inline comments on the PR

Prefer the PR provider's native inline-comment tool when available.

For GitHub with `gh`, a single-line inline comment can be posted through the
pull request review comments API:

```bash
gh api repos/:owner/:repo/pulls/PR_NUMBER/comments \
  -f body='[Score: N/10] ...' \
  -f commit_id='HEAD_SHA' \
  -f path='path/to/file.ext' \
  -F line=LINE_NUMBER \
  -f side='RIGHT'
```

Use the PR head SHA from:

```bash
gh pr view PR_NUMBER --json headRefOid
```

When commenting on deleted lines, use `side='LEFT'` and the old-file line number.
When provider tooling supports batched review comments, prefer one submitted
review over many separate API calls.

After posting comments, verify that they were accepted by the provider. If
authentication or tooling prevents posting, report the blocker and provide the
exact inline comment bodies with file and line numbers.

## Step 7 - Calculate the overall PR score

Score the PR from `0/10` to `10/10`. Weight the score by:

- Requirement/context fit: 35%
- Code logic and edge-case correctness: 25%
- Infra/database safety: 20%
- Test coverage and verification: 15%
- Maintainability and repository fit: 5%

Overall scoring guide:

- `0-2/10`: Does not satisfy the ticket, is unsafe to deploy, or has severe
  security/data-loss risk.
- `3-4/10`: Major context mismatch or correctness gaps; request changes.
- `5-6/10`: Partially satisfies the ticket, but notable gaps or risks remain.
- `7-8/10`: Satisfies the ticket with minor or moderate follow-ups.
- `9/10`: Strong implementation with only small improvements.
- `10/10`: Fully satisfies context, has strong tests, and infra/db changes are
  safe, reversible, and well documented.

Use the score that reflects the current PR state, not the expected state after
future fixes.

## Step 8 - Post the final summary comment

Post a final PR comment after inline comments. The summary must include:

```markdown
## Hank Code Review Summary

Overall score: N/10

Context reviewed:
- Ticket/requirement: ...
- Acceptance criteria checked: ...

Result:
- ...

Infra/DB review:
- [DB] ...
- [INFRA] ...

Inline comments posted:
- N comments

Verification:
- Tests/checks reviewed or run: ...
- Not run / unavailable: ...
```

If no inline findings were found, say that explicitly and still post the final
summary comment with the overall score and verification status.

For GitHub:

```bash
gh pr comment PR_NUMBER --body-file /path/to/summary.md
```

## Final response to the user

Keep the chat response concise. Include:

- PR reviewed.
- Overall score.
- Number of inline comments posted.
- Any posting/tooling blocker.
- Tests or checks run, if any.

Do not paste the whole PR review in chat if it was successfully posted to the
PR.
