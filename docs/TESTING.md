# Testing — Marketing_Council (MC)

## Smoke test pattern

Invoke the council on a generic non-production prompt and verify the output shape:

```
marketing-council review hero copy: "Simple websites for small businesses"
```

**Expected output (smoke pass criteria):**

- [ ] Substrate intake (3 questions) appears first.
- [ ] Three rounds: Pitcher + Skeptic per round.
- [ ] Round 1 → 2 → 3 produce distinct attack vectors (Skeptic does not repeat).
- [ ] Each per-round role output ≤150 tokens.
- [ ] Hormozi verdict ≤400 tokens; one of SHIP / EDIT / KILL.
- [ ] Foreman pass produces 4 check results (PASS or named issue).
- [ ] Foreman-amended final edit list contains ≤5 items.
- [ ] Total output ≤1,700 tokens.
- [ ] Skeptic test has binary/numeric threshold, <72h, <$50.
- [ ] Liaison `For peers:` line present.
- [ ] Zero generic-phrase hits: "leverage," "best-in-class," "robust," "scalable," "game-changing."

## Regression checks before release

1. Smoke test above.
2. JSON validation:
   ```bash
   node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'))"
   node -e "JSON.parse(require('fs').readFileSync('.claude-plugin/marketplace.json','utf8'))"
   ```
3. Install script syntax check:
   ```bash
   node --check install.cjs
   node --check install.js
   ```
4. Install dry-run (outside source repo):
   ```bash
   MARKETINGCOUNCIL_FORCE_INSTALL=1 node install.cjs
   ```
5. SHA-256 verification of installed SKILL.md vs source.

## CI

`.github/workflows/validate-skill.yml` runs on PR + push to main:
- File presence check
- JSON validity
- Frontmatter check
- Install script syntax
- Secret leak scan

No external secrets required.

## Manual protocol audit (before merging SKILL.md changes)

- [ ] 4 roles unchanged (Pitcher, Skeptic, Hormozi, Foreman).
- [ ] Token budget unchanged (1,700 cap).
- [ ] Verdict modes unchanged (SHIP / EDIT / KILL).
- [ ] Foreman cannot add new edits.
- [ ] Ethical floor preserved (no false scarcity / fake proof / etc.).
- [ ] Liaison Block preserved in Foreman output.
