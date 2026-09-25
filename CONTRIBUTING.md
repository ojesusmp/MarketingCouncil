# Contributing to Marketing_Council

Thanks for your interest in improving the Marketing Council. This document explains how to propose changes, the design constraints, and how the maintainer reviews contributions.

## Ways to contribute

- **Bug reports** — open an issue using the bug template.
- **Feature requests** — open an issue using the feature template. Describe the user problem first, then propose a solution.
- **Pull requests** — small, focused, with tests or a manual verification plan.
- **Documentation** — README, CHANGELOG, EXAMPLES improvements are always welcome.

## Pull request workflow

1. Fork the repo and create a feature branch from `main`.
2. Make your change. Keep diffs small and focused — one logical change per pull request.
3. Update `CHANGELOG.md` under an `## [Unreleased]` heading describing what you changed.
4. If you touched `SKILL.md`, also update `docs/COUNCIL_PROTOCOL.md` and `README.md` so they stay in sync.
5. Run the smoke test in `docs/TESTING.md`.
6. Open a pull request against `main` using the provided template.
7. Be patient — review may take a few days.

## How to test changes

- Run the smoke test pattern in `docs/TESTING.md`.
- Validate JSON files with `node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'))"`.
- Validate the install script syntactically: `node --check install.cjs`.
- For protocol changes, run the council on at least 3 distinct prompts and verify output shape.

## How to avoid scope creep

The council has documented design constraints. Proposals that exceed them are declined unless they show the existing roles cannot cover the concern without overlap.

- **4 roles only.** Adding a 5th role recreates the v1 12-seat sprawl. Declined.
- **1,700-token output cap.** Exceeded budget = filler, not signal.
- **Three rounds only.** No pre-rounds, no follow-up rounds.
- **SHIP / EDIT / KILL verdict only.** No hedged verdicts.
- **Foreman audits, never re-judges.** Foreman cannot add edits Hormozi did not propose.

## Coding conventions

- Match the existing code style. If you would do it differently personally, match the file you are editing.
- Use plain ASCII characters in source unless the file requires Unicode for content reasons.
- Do not add new top-level dependencies without a clear justification in the PR description.
- Do not add new top-level files unless you are also updating documentation that references them.

## Protocol change requirement

Any change to `SKILL.md` protocol behavior MUST include:

1. Updated `README.md` (Council seats / Defaults / scope section if affected).
2. New `## [Unreleased]` entry in `CHANGELOG.md`.
3. Updated `docs/COUNCIL_PROTOCOL.md` digest.
4. Updated `docs/TRIGGERS.md` if joint-trigger rule changed.

PRs that change SKILL.md without updating those three files will be requested to amend.

## Reporting security issues

Do NOT open a public issue for security-related reports. Follow the process in [SECURITY.md](./SECURITY.md).

## Code of conduct

By participating in this project, you agree to abide by the [Contributor Covenant](./CODE_OF_CONDUCT.md).
