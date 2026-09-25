# Security policy — Marketing_Council

## What lives in this repository

A Claude Code skill specification (`SKILL.md`) and supporting documentation. No application backend. No database. No secrets at rest.

## What MUST NOT live in this repository

- API keys, tokens, or credentials of any kind.
- Customer data (real names, emails, phone numbers, business identifiers).
- Personal or private business records.
- Internal pricing, contracts, or commercial terms of any real party.
- Any data that would identify a real prospect, customer, or partner.

Examples in `docs/EXAMPLES.md` MUST use generic / fictional scenarios. If a worked example references a real business decision, anonymize it before merging.

## Supported versions

| Version | Supported |
|---------|-----------|
| `2.0.0` and newer | Yes |
| Older versions | No |

Security fixes are backported only to the most recent minor version line.

## Reporting a vulnerability

If you discover a security issue, report it privately.

### How to report

1. Do NOT open a public GitHub issue.
2. Use GitHub's private vulnerability reporting feature on this repository: open the "Security" tab and follow the prompts under "Report a vulnerability." That submission is visible only to maintainers.
3. Alternative: email ojesusmp@gmail.com.

### What to include

- A clear description of the issue and its impact.
- Steps to reproduce, or a minimal proof of concept.
- The affected version(s).
- Any mitigating factors or workarounds you have identified.

### What to expect

- Acknowledgment within 7 days.
- An initial assessment and proposed remediation timeline within 14 days.
- A fix released as a patch version, with a corresponding CHANGELOG entry crediting the reporter (if they wish to be credited).

## Council-use security boundary

This council MUST NOT be used to approve:

- False or unverifiable public claims (Hormozi's ethical floor enforces; cut on detection).
- Marketing copy promising features that do not exist.
- Manufactured scarcity, fake testimonials, fake social proof.
- Bait-and-switch offers.
- Claims that mislead a regulated audience (medical, financial, legal, etc.).

Foreman audits Hormozi's verdict for these violations. Maintainers reviewing PRs that touch refusal/ethical-floor rules MUST verify the boundary is preserved.

## Past advisories

None at this time.
