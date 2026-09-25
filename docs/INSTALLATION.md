# Installation — Marketing_Council

Three discrete paths. Pick one.

## 1. Claude Code plugin marketplace

```
/plugin marketplace add ojesusmp/Marketing_Council
/plugin install marketing-council@marketing-council
```

**Verify:** open a fresh Claude Code conversation, trigger the skill name, and confirm it responds.

## 2. Git clone (manual)

```bash
git clone https://github.com/ojesusmp/Marketing_Council.git
```

POSIX:
```bash
mkdir -p ~/.claude/skills/marketing-council
cp Marketing_Council/SKILL.md ~/.claude/skills/marketing-council/SKILL.md
```

Windows PowerShell:
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\marketing-council" | Out-Null
Copy-Item "Marketing_Council\SKILL.md" "$env:USERPROFILE\.claude\skills\marketing-council\SKILL.md"
```

**Verify SHA-256:**
```bash
sha256sum ~/.claude/skills/marketing-council/SKILL.md
```

## 3. npm

```bash
npm install -g @ojesusmp/marketing-council
```

Postinstall (`install.cjs`) copies SKILL.md to `~/.claude/skills/marketing-council/`, verifies SHA-256, and refuses to run inside the source repo unless `MARKETINGCOUNCIL_FORCE_INSTALL=1`.

Legacy `install.js` remains for `npx @ojesusmp/marketing-council` invocation; both paths produce the same installed SKILL.md.

## Uninstall

```bash
rm -rf ~/.claude/skills/marketing-council/
npm uninstall -g @ojesusmp/marketing-council
```

## Troubleshooting

- **Skill not detected** — restart Claude Code; confirm installed SKILL.md path.
- **SHA-256 mismatch** — re-run `npm install`; do not edit installed SKILL.md.
- **Two install scripts** — `install.cjs` is the postinstall (sibling-parity); `install.js` is the legacy npx entry. Both safe.
