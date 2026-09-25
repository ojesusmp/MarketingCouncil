# Council Protocol — Marketing_Council (MC)

Authoritative protocol lives in [`SKILL.md`](../SKILL.md). This file is a digest for maintainers and contributors.

## Identity

- **Name:** Marketing Council
- **Codename:** MC (4 roles)
- **Scope:** asset-level marketing critique (page, copy, offer, hook, ad, email, post)
- **Output budget:** 1,700 tokens runtime; 600 words for joint sessions

## Roles

| # | Role | Voice | Owns |
|---|------|-------|------|
| 1 | **Pitcher** | Argues the asset will work | Claim, mechanism, evidence in substrate, strongest single edit |
| 2 | **Skeptic** | Argues the asset will fail | Counter-claim, failure mechanism, substrate evidence for failure, cheapest disconfirming test (<72h, <$50) |
| 3 | **Hormozi** | Judge (round 3 only) | SHIP / EDIT / KILL verdict using value equation, max 5 edits |
| 4 | **Foreman** | Discipline audit (after Hormozi) | 4 discipline checks, amended final edit list |

## Execution flow

```
1. Intake (3 substrate questions)
2. Round 1: Pitcher → Skeptic
3. Round 2: Pitcher (revised) → Skeptic (new attack)
4. Round 3: Pitcher (final) → Skeptic (final, restate test)
5. Hormozi reads all 6 → raw verdict
6. Foreman runs 4 checks → amended final edit list
```

## Hormozi verdict block

```
Asset in one sentence: ...
Strongest Pitcher round: R<n> — ...
Strongest Skeptic round: R<n> — ...
Verdict: SHIP / EDIT / KILL
Required edits (if EDIT): max 5, each with location + current + replacement + reason
Skeptic test the operator must run: <test + threshold + deadline>
Highest-leverage move: <one sentence>
```

## Foreman pass

4 checks (in order):

1. **Surfaced assumptions** — any uncited claim flagged `cite or downgrade`.
2. **Minimum edits** — edit collisions flagged for sequencing or merge.
3. **Surgical traceability** — over-broad edits narrowed to cited substrate evidence.
4. **Verifiable test threshold** — Skeptic test must have binary/numeric pass-fail, <72h deadline, <$50 cost.

Foreman cannot add new edits. Foreman cannot rewrite the verdict.

## Token budget targets

| Metric | Target | Failure threshold |
|---|---|---|
| Total output tokens | ≤1,700 | >2,000 = abort |
| Pitcher / Skeptic per round | ~150 | >250 = filler |
| Hormozi verdict | ~400 | >600 = ceremony |
| Foreman pass | ~200 | >300 = re-judging |
| Distinct Skeptic vectors across 3 rounds | ≥2 | 1 = Skeptic looped |
| Edits after Foreman | ≤5 | >5 = unfocused |

## Ethical floor

Hormozi cuts these from the edit list:
- False scarcity
- Fake testimonials
- Manufactured urgency
- Bait-and-switch

## Liaison Block (cross-council)

Foreman's amended output ends with:

```
For peers: <one line — what Tech / Sales / Operations / Decision must know>
```

See `docs/TRIGGERS.md` for joint-trigger rule.
