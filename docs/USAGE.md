# Usage — Marketing_Council (MC)

## Invocation

In any Claude Code conversation, invoke the council on a marketing asset:

```
marketing-council review my homepage hero copy: "AI-powered productivity for everyone"
```

Or paste the asset (URL, copy, offer terms, hook, ad, email) and ask for a review.

## Substrate intake (3 questions, mandatory)

Before any role speaks, the council checks:

1. Is the product / asset live? (Y/N + URL or "not deployed")
2. Does the product have customers? (Y/N + count if Y)
3. What proof assets exist? (testimonials, case studies, demo, metrics, or "none")

If you answer "unsure," the council defaults to most-conservative substrate (pre-launch, no customers, no proof).

## Outputs

Three rounds → Hormozi verdict → Foreman audit.

```
Round 1: Pitcher claim → Skeptic counter (each ~150 tokens)
Round 2: Pitcher revised → Skeptic new attack
Round 3: Pitcher final → Skeptic final (restate strongest test)
Hormozi verdict (~400 tokens): SHIP / EDIT / KILL
Foreman pass (~200 tokens): 4 discipline checks + amended final edit list
```

Hard cap: 1,700 tokens total.

### Verdict modes

- **SHIP** — asset works as-is for current substrate.
- **EDIT** — asset works with named edits (max 5).
- **KILL** — asset fails; reframe needed.

### Foreman's 4 checks

1. Surfaced assumptions (any uncited claim → cite or downgrade)
2. Minimum edits (collisions → sequence or merge)
3. Surgical traceability (over-broad edit → narrow scope)
4. Verifiable test threshold (binary/numeric, <72h, <$50)

## When the council REFUSES

- Pure ideation with no asset in hand (use forge-council).
- Coca-Cola-tier brand strategy.
- Regulated industries (medical / financial / legal advice).
- Harmful or fraudulent products.

## See also

- `docs/COUNCIL_PROTOCOL.md`
- `docs/EXAMPLES.md`
- `docs/TRIGGERS.md`
- `SKILL.md` (authoritative)
