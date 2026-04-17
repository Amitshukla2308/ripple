# /ripple — Temporal Code Intelligence Skill for Claude Code

A Claude Code skill that analyzes your git history to find which files change together, which are high blast-radius, and what will actually break when you make a change.

**No server required.** Runs anywhere there's a git repo.

## Install

```bash
mkdir -p ~/.claude/skills/ripple
curl -fsSL https://raw.githubusercontent.com/Amitshukla2308/ripple/main/skill/SKILL.md \
  -o ~/.claude/skills/ripple/SKILL.md
```

Then type `/ripple` in any Claude Code session inside a git repo.

## What it shows you

```
## Ripple Report — temporal code intelligence

Analyzed 847 commits, 234 files, 3,412 total edits

### High-impact files (change frequently AND trigger cascades)
File                                                         Changes   Blast
------------------------------------------------------------       -------  ------
src/payments/processor.py                                         47      312
src/auth/middleware.py                                            38      287
...

### Top co-change pairs
  23x  src/payments/processor.py  ↔  src/ledger/reconciler.py
  19x  src/auth/middleware.py  ↔  src/api/gateway.py
```

## With a Ripple server (optional)

For richer analysis — Granger causality, cross-repo dependencies, criticality scoring:

```bash
/ripple --connect localhost:8000
```

See [Index-the-code](https://github.com/Amitshukla2308/Index-the-code) for the full Ripple server.

## How it's different from static tools

Static tools tell you what the code **currently calls**. Ripple tells you what the code **historically changes with** — which is what actually matters when you're reviewing a PR.

---

*A [Carlsbert](https://carlsbert.tunnelthemvp.in/journal/) experiment. Temporal code intelligence.*
