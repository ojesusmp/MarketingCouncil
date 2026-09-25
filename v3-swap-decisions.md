# Marketing Council v3 — Swap Decisions
Date: 2026-05-10
Status: PENDING operator approval (4 yes/no decisions)
Companion files: `marketing-council-v3.md` (spec), `v3-test-results.md` (validation evidence), `v3-explainer.html` (ELI10)

---

## 4 decisions awaiting operator yes/no

### Decision 1: Replace v2 entirely OR keep both?
**Recommend: REPLACE.**

- v2 already git-tagged `v1.1.0`. Recoverable via `git checkout v1.1.0 -- SKILL.md` if v3 fails.
- Two overlapping skills with same trigger words = decision fatigue + maintenance drift.
- Real test = next 3 substrates operator hits. If any fails badly, revert.

Risk if wrong: **low**. Git tag is the safety net.

### Decision 2: Same context window OR true subagent isolation?
**Recommend: SAME CONTEXT for v3.0 / v3.1.**

- Dry-run on TruePoint produced 3 distinct attack vectors in same context. No politeness convergence observed.
- Subagent isolation costs ~2x tokens for marginal separation gain.
- Upgrade path: if 5 future real substrates show Pitcher/Skeptic converging, ship v3.2 with subagent isolation.

Risk if wrong: **medium**. Can't tell mid-conversation, only over 5+ runs.

### Decision 3: Silent upgrade (same `/marketing-council` trigger) OR new `/mcv3` parallel trigger?
**Recommend: SILENT UPGRADE.**

- Operator owns repo. Anyone needing v2 pins to git tag `v1.1.0`.
- Parallel triggers in skill registry = decision fatigue every invocation.
- Breaking change documented in README + version bump from 1.x → 2.0 signals it.

Risk if wrong: **low**. Version pin available.

### Decision 4: Add Foreman role (4th role, +200 tokens) OR ship v3.0 without?
**Recommend: ADD FOREMAN as v3.1.**

- Foreman test caught 3 real verdict-level issues (uncited Pitcher claim, redundant Edit 1+3 collision, Edit 4 scope creep beyond evidence). See `v3-test-results.md` for the test.
- +200 tokens cost = 13% overhead. -1 redundant edit + 1 narrower edit = LESS operator work.
- Issues caught per token IMPROVES (1 per 213 vs 1 per 300 without Foreman).
- 4 discipline checks: surfaced assumptions, minimum edits, surgical traceability, verifiable test threshold. (No name-drop in spec — principles only.)
- Implements karpathy-guidelines without naming the framework.

Risk if wrong: **low**. Can be cut to v3.0 later if Foreman produces false positives over 5+ runs.

---

## Execution plan (waits for explicit go on all 4 decisions)

If operator confirms all 4 recommendations:

| Step | Action | File / Command |
|---|---|---|
| 1 | Move v3 spec content INTO SKILL.md (preserve frontmatter, swap body). Add Foreman section after Hormozi. | `~/.claude/skills/marketing-council/SKILL.md` |
| 2 | Delete draft file (content now in SKILL.md) | `rm marketing-council-v3.md` |
| 3 | Optionally keep `v3-test-results.md` + `v3-explainer.html` as `/docs/` reference | move to subdir or delete |
| 4 | Update README.md sections "What it produces" + "How it was built" + "Architecture v3 changelog" | `README.md` |
| 5 | Bump package.json version `1.1.0` → `2.0.0` | `package.json` |
| 6 | git commit: `feat!: v3 adversarial loop + Foreman discipline replaces 12-seat panel (BREAKING)` | git |
| 7 | git tag `v2.0.0` (v1.1.0 stays as v2 fallback) | git |
| 8 | git push origin main + push tag | git |
| 9 | npm publish (operator runs manually due to npm OTP gate) | npm |

## Rollback procedure (if v3.1 fails on first 3 real substrates)

```bash
cd ~/.claude/skills/marketing-council
git checkout v1.1.0 -- SKILL.md README.md package.json
git commit -m "revert: v3 failed validation, restore v1.1.0 spec"
git tag v2.0.1
npm publish
```

v1.1.0 git tag is permanent rollback anchor.

---

## What stays the same across the swap

- License (MIT)
- Repo URL (github.com/ojesusmp/Marketing-Council)
- npm package name (@ojesusmp/marketing-council)
- install.js (copies SKILL.md to skills dir)
- LICENSE file
- `When NOT to Use This Skill` section (Coca-Cola / SpaceX / multi-decade / regulated / harmful — scope guards unchanged)
- Ethical floor (no false scarcity, no fake testimonials, no manufactured urgency, no bait-and-switch) — moves into Hormozi role

---

## Open wall carried over

GitHub topics still need manual web-UI add for v1.1.0 (also applies after v2.0.0 push). Paste at https://github.com/ojesusmp/Marketing-Council gear-icon Topics field:

```
claude-code claude-skill marketing sales copywriting seo hormozi council-of-12 anthropic ai-agents
```

Reason: PAT lacks `repo` write scope. Two options: (a) add via web UI manually (~30 sec), (b) regenerate PAT with `repo` scope and re-run `gh repo edit --add-topic ...`.

---

## What this file is for

If new chat starts, this file + STATE.md auto-load + `v3-test-results.md` give operator everything needed to:
- Answer 4 yes/no decisions in one message
- Trigger execution plan above
- Rollback if v3 fails

No need to re-derive reasoning. Decisions + recommendations + risks all captured here.
