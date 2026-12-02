---
name: diagnose-ci
description: >-
  Diagnose and fix CI/CD failures using the operator's standard loop: gather
  remote failing checks first, find root cause, choose short-/mid-/long-term
  fix with ambition but pragmatic shortcuts for trivial breaks, then verify
  locally on the failed steps and expand to affected Nx projects when the fix
  footprint is wider. Use when CI or GitHub Actions is red, when debugging a
  workflow, when a PR check fails, or when the user says diagnose CI, fix CI,
  or /diagnose-ci.
---

# Diagnose CI

Structured loop for CI/CD failures. When the repo documents a local mirror of CI (for example `scripts/ci/local-development-checks.sh` or `/ci-preparation`), use it for Phase 5. Pair with a merge-readiness skill (for example `babysit`) when the goal is more than fixing one check.

## Triggers

- GitHub Actions or PR checks failing
- Local step matches a red remote job
- Flaky or environment-specific CI-only failure
- User asks to diagnose CI, fix CI, or walk a red pipeline

## Phase 1 — Gather remote signal (when a run exists)

Start from what CI actually ran. Do not guess the failing command.

1. Resolve context: current branch PR (`gh pr view --json number,headRefName,baseRefName,statusCheckRollup`) or the workflow run the user named.
2. List failing checks:

```bash
gh pr checks <pr> --json name,bucket,state,workflow,link
```

3. For each failed check, open logs (`gh run view <run-id> --log-failed` or the check `link`). Extract the **first actionable error** (failing command, file, assertion, exit code). Ignore trailing noise.
4. Map each remote job to a local counterpart:
   - Nx affected jobs → `pnpm exec nx affected …` or the repo's nx-affected CI step
   - Monorepo package jobs → the matching script in the repo's local CI walk (`--list` when available)
   - Deploy / IAC-only jobs → note as out of scope unless the change touched those paths

If there is no remote run yet, skip to Phase 2 using the user's description and the likely local step from repo docs.

## Phase 2 — Understand root cause

Before editing, state a one-sentence **symptom → cause** hypothesis grounded in log evidence.

- **Regression**: introduced on this branch (diff, new dependency, config drift).
- **Environment**: host vs container split, toolchain version, missing services, cache, flaky network.
- **Contract**: API/schema drift, boundary or lint rule, locked E2E or contract tests.
- **Misconfiguration**: workflow, env var, wrong base branch for affected commands.

Read the smallest slice of code/config that explains the failure. Do not stack speculative fixes.

## Phase 3 — Choose fix horizon

Classify the remedy and **say which horizon you lean toward** before implementing.

| Horizon | When | Examples |
| -------- | ------ | ---------- |
| **Short-term** | Obvious, localized, low risk; unblocks CI now | Typo, missing import, wrong step name, regenerate lockfile or API client, one assertion |
| **Mid-term** | Recurring pattern or missing guardrail on touched surface | Shared helper, CI step alignment, test covering the bug, nx target on an affected project |
| **Long-term** | Structural debt, wrong abstraction, repeated manual toil | Workflow redesign, retiring duplicate jobs, platform-wide lint policy |

**Default bias:** stay ambitious — prefer mid-term when the same class of failure will return. **Exception:** when the failure is genuinely trivial (single-line, clear typo, stale generated artefact), ship the short-term fix immediately; do not gold-plate.

If long-term is right but out of scope for this PR, implement the minimal short-term unblock and **record** the mid/long follow-up in the handover or PR description (no drive-by refactors).

## Phase 4 — Fix

- One root cause per iteration when possible.
- Respect repo guardrails (human-locked tests, host vs container split, serial heavy linters).
- Use focused repo skills when they apply (for example backend test or package scaffolding skills).

## Phase 5 — Verify locally

### 5a — Re-run what failed remotely

Map each failed remote check to **one** local atomic step or command, then run only that. Prefer the repo's documented local CI script when present:

```bash
bash scripts/ci/local-development-checks.sh --list
bash scripts/ci/local-development-checks.sh --skip-install <step>
```

When the repo uses another entrypoint, follow its CI preparation docs instead.

For a single test file or grep, use the stack's usual filter (package manager test runner, dockerized suite, or Playwright spec / `--last-failed` after a build exists).

First install step in a verification pass: run `install` (or equivalent) once; later steps skip reinstall when the script supports it.

### 5b — Expand when the fix footprint is wider

Re-run only the failed jobs when the change is tightly scoped (one file, one package, one workflow step).

Widen verification when the fix touches shared config, workspace packages, CI scripts, `nx.json`, or cross-cutting types:

```bash
pnpm exec nx graph
pnpm exec nx affected -t lint,typecheck,test --base=origin/main --head=HEAD
```

Prefer `nx affected` over full monorepo slices unless the user asks for a full regression or named slice in the local CI script.

Interpret `nx graph` when deciding which **downstream consumers** might break (dependency edges, not just the edited project).

### 5c — Remote confirmation

After push, use `gh pr checks` as source of truth. Retry a plausible flake once (`gh run rerun --failed`); do not spin reruns.

## Output template

Report in this shape:

1. **Failed checks** — names and links
2. **Root cause** — evidence from logs
3. **Fix horizon** — short / mid / long and which you chose
4. **Change** — files and rationale (one paragraph)
5. **Local verification** — commands run and pass/fail
6. **Expanded scope** — if any: why `nx affected` or extra steps were needed
7. **Remote status** — green / still failing / waiting on CI

## Anti-patterns

- Fixing symptoms in CI config without understanding the failing command
- Running full CI slices in parallel when the repo requires serial heavy steps
- Broad refactors while CI is red
- Weakening locked or human-approved test contracts to greenwash CI
- Claiming green without re-running the same class of check that failed remotely