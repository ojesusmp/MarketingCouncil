# Release Checklist — Marketing_Council

Run this checklist before every release tag.

## Pre-flight

- [ ] `CHANGELOG.md` has an entry for the new version.
- [ ] `package.json` `version` matches the new tag.
- [ ] `.claude-plugin/marketplace.json` `metadata.version` matches.
- [ ] `LICENSE` year is current.
- [ ] No secrets, tokens, API keys, or personal data in any file.
- [ ] No real customer / prospect data in `docs/EXAMPLES.md`.

## Validation

- [ ] `docs/TESTING.md` smoke test passes.
- [ ] CI workflow `.github/workflows/validate-skill.yml` passes.
- [ ] Both `install.cjs` and `install.js` validate via `node --check`.
- [ ] SHA-256 of installed SKILL.md matches source after `MARKETINGCOUNCIL_FORCE_INSTALL=1 node install.cjs`.

## Documentation

- [ ] README.md install section still accurate.
- [ ] `docs/INSTALLATION.md` references current commands.
- [ ] `docs/COUNCIL_PROTOCOL.md` matches `SKILL.md`.
- [ ] `docs/TRIGGERS.md` matches current joint-trigger rule.

## Tag + publish

1. Commit with descriptive message (no `--no-verify`).
2. Tag: `git tag -a v<X.Y.Z> -m "release: v<X.Y.Z>"`
3. Push: `git push origin main --tags`
4. Create GitHub release referencing the CHANGELOG entry.
5. (Optional) `npm publish` if publishing to npm.

## Post-release

- [ ] Smoke-test from clean install on at least one target platform.
- [ ] Update sibling councils' registry list if seats changed.
- [ ] Close milestone issues.

## Rollback

If a release breaks:
1. `git revert <commit>` OR checkout previous tag.
2. Re-publish patch.
3. CHANGELOG entry noting regression.
