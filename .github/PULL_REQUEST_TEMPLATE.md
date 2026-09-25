# Pull request

## What does this PR change?

(One or two sentences. Reference the issue if one exists.)

## Why is this change needed?

(Problem this solves. Link to issue or discussion if applicable.)

## Type of change

- [ ] Documentation only
- [ ] Bug fix (no behavior change in council protocol)
- [ ] Protocol change (modifies SKILL.md behavior)
- [ ] Tooling / CI / packaging
- [ ] Other (describe)

## Verification

How did you test this?

- [ ] Smoke test from `docs/TESTING.md` passes
- [ ] JSON files validate
- [ ] `node --check install.cjs` (and `install.js` if touched) passes
- [ ] Manual end-to-end invocation produced expected output shape

## Documentation

If this PR changes `SKILL.md`, confirm:

- [ ] `README.md` updated
- [ ] `CHANGELOG.md` updated under `## [Unreleased]`
- [ ] `docs/COUNCIL_PROTOCOL.md` updated
- [ ] `docs/TRIGGERS.md` updated if joint-trigger rule changed

## Scope

- [ ] No new external dependencies added
- [ ] No secrets, tokens, or customer data added
- [ ] No legacy / deprecated folders deleted (unless explicitly requested in the linked issue)

## Checklist

- [ ] Branch is up to date with `main`
- [ ] CI passes
- [ ] I read CONTRIBUTING.md
