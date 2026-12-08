# Paperclip — WORKFLOW

Invoke `bakers:bb-workflow` and follow it for the ticket's current state.

## bb-phase-provision

None: this repository is retired (README) and has no runtime left.

## bb-phase-validate

| When | Command |
|---|---|
| Any change | `git ls-files Dockerfile package.json pnpm-lock.yaml agent bakers-bridge scripts/skills.sh scripts/collect-skills.mjs scripts/image-smoke.sh ':(glob)tests/*.test.mjs' tests/fixtures .github/workflows` prints nothing |

## bb-phase-deliver

Changes reach `main` through a GitHub pull request. Pull request titles are Conventional Commits
subjects (`feat: …`, `fix: …`, `ci: …`). This repository is public: a diff with a secret, token or
customer name is not delivered.

## bb-phase-transition

| State | Origin label |
|---|---|
| qualification | doing |
| plan | doing |
| working | doing |
| review | doing |
| done | review |
