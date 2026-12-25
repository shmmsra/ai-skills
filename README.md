# ai-skills

[![Publish dist](https://github.com/shmmsra/ai-skills/actions/workflows/publish-dist.yml/badge.svg?branch=main)](https://github.com/shmmsra/ai-skills/actions/workflows/publish-dist.yml)

A collection of reusable AI agent skills. Install them into any repo in seconds, for Claude Code, Cursor, GitHub Copilot, Gemini CLI, Antigravity, Windsurf, or Aider.

## Quick install

**macOS / Linux**
```bash
curl -fsSL https://raw.githubusercontent.com/shmmsra/ai-skills/main/scripts/install.sh | bash
```

**Windows (PowerShell)**
```powershell
irm https://raw.githubusercontent.com/shmmsra/ai-skills/main/scripts/install.ps1 | iex
```

Both scripts are interactive — they ask which skills to install, whether to install at the project or user level, and which agents to target.

Re-running the installer is safe — if the installed version already matches the source, the skill is skipped silently. To force-update regardless of version:

```bash
curl -fsSL https://raw.githubusercontent.com/shmmsra/ai-skills/main/scripts/install.sh | bash -s -- --update
# or:  UPDATE_MODE=1 curl -fsSL ... | bash
```

```powershell
# Downloaded version:
.\install.ps1 -Update
# Piped version:
$env:UPDATE_MODE=1; irm https://raw.githubusercontent.com/shmmsra/ai-skills/main/scripts/install.ps1 | iex
```

The scripts also auto-detect if the target folder is a git repo and add per-skill `linguist-vendored` entries to `.gitattributes` (suppresses skill files from GitHub's language stats). Only files installed by the script are marked — any skills you author yourself are untouched.

> **Upgrading from an older install?** Earlier versions wrote broad patterns (`.claude/skills/** linguist-vendored` and `.cursor/rules/*.mdc linguist-vendored`). Those still work but also mark *your own* skills as vendored. Remove them manually from `.gitattributes` if you want per-skill scoping.

### What gets installed where

| Agent | Project-level | User-level |
|---|---|---|
| Claude Code | `.claude/skills/<name>/` | `~/.claude/skills/<name>/` |
| Cursor | `.cursor/rules/<name>.mdc` | *(falls back to project)* |
| GitHub Copilot | `.github/skills/<name>/` | `~/.copilot/skills/<name>/` |
| Gemini CLI | `.gemini/skills/<name>/` | `~/.gemini/skills/<name>/` |
| Antigravity | `.agents/skills/<name>/` | `~/.gemini/config/skills/<name>/` |
| Windsurf | `.windsurfrules` | `~/.windsurfrules` |
| Aider | `CONVENTIONS.md` | *(falls back to project)* |

> **Claude Code**, **GitHub Copilot**, **Gemini CLI**, and **Antigravity** get the full skill directory (SKILL.md + all supporting files) as a native agent skill, invokable as `/<name>` or on demand. All other agents receive only the skill body, formatted for their instruction-file convention; supporting files such as `templates/` and `reference/` are not copied for them.
>
> **Copilot note**: Copilot CLI does *not* read `~/.claude/skills/` — user-level skills must live in `~/.copilot/skills/` (or `~/.agents/skills/`). Older installer versions appended skills to `.github/copilot-instructions.md`; re-running the installer for Copilot removes that legacy block automatically.
>
> **Gemini CLI & Antigravity note**: `GEMINI.md` and `~/.gemini/GEMINI.md` are always-on rules files, not skills. Older installer versions appended skills there; re-running the installer for Gemini CLI or Antigravity removes that legacy block automatically.

---

## Layout

Skills live under `skills/`, one directory per skill. Repo meta files (`scripts/`, `docs/`, `Makefile`, etc.) stay at the root and are never installed into consumers.

```
ai-skills/
├── skills/
│   ├── <skill-name>/
│   │   ├── SKILL.md
│   │   └── (optional: references/, templates/, etc.)
│   └── ...
├── scripts/
│   ├── install.sh
│   └── install.ps1
└── ...
```

## How Claude discovers skills

Claude only looks **one level deep** inside `.claude/skills/` — it does not recurse into subdirectories. A skill at `.claude/skills/<skill-name>/SKILL.md` is found; a skill at `.claude/skills/ai-skills/<skill-name>/SKILL.md` is not.

## Consuming this repo via git subtree

Skills are published to a dedicated `dist` branch that contains **only** the skill directories at the root — no `scripts/`, `docs/`, or other repo files. This branch is auto-updated by CI on every push to `main` that changes `skills/**`.

### Initial setup (run once in the consuming repo)

```bash
git subtree add --prefix=.claude/skills https://github.com/shmmsra/ai-skills dist --squash
```

### Pulling updates

```bash
git subtree pull --prefix=.claude/skills https://github.com/shmmsra/ai-skills dist --squash
```

### Optional Makefile snippet

Copy this into your consuming repo's `Makefile`:

```makefile
SKILLS_REMOTE := https://github.com/shmmsra/ai-skills
SKILLS_BRANCH := dist

skills-update:
	git subtree pull --prefix=.claude/skills $(SKILLS_REMOTE) $(SKILLS_BRANCH) --squash
```

## Editing convention

Edit skills in this repo and pull them into consumers. Do not edit the vendored copy inside a consumer repo — `git subtree push` works in theory but gets fiddly when histories diverge. Treat the consumer copy as read-only.

## Tip: suppress language stats in consumers

If you're using the install script, this is handled automatically per-skill. If you're vendoring skills another way (e.g. git subtree), add per-skill lines to `.gitattributes`:

```
.claude/skills/<skill-name>/** linguist-vendored
.cursor/rules/<skill-name>.mdc linguist-vendored
```

Per-skill entries keep the rule scoped to vendored files only — your own custom skills in the same folder still count toward GitHub's language stats.

---

## AI-Driven SDLC

This repo is developed by humans + AI agents using the [ai-sdlc-bootstrap](https://github.com/shmmsra/ai-skills) workflow. Before contributing:

- **Read first**: [`docs/agents/OVERVIEW.md`](docs/agents/OVERVIEW.md) (context), [`docs/agents/CONVENTIONS.md`](docs/agents/CONVENTIONS.md) (rules), [`docs/agents/STATUS.md`](docs/agents/STATUS.md) (current state)
- **Workflow**: [`CONTRIBUTING.md`](CONTRIBUTING.md) — plan → approve → implement → manual test → commit
- **Tickets**: [`docs/issues.md`](docs/issues.md) (`AISKL-NNN` prefix)

```bash
make setup-hooks   # one-time: installs pre-commit gate
make check         # run before every commit
```

---

## License

Released under the [MIT License](./LICENSE) — Copyright (c) 2026 Shivam Mishra.

You are free to use, copy, modify, and redistribute these skills and install
scripts, including in commercial projects. The software is provided **"AS IS",
without warranty of any kind**. The author accepts **no liability** for any
damages, data loss, broken builds, or other consequences arising from use of
this code. See [`LICENSE`](./LICENSE) for the full text.
