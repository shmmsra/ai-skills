# ai-skills — Current Status & Backlog

> Updated: 2026-12-25
> For the full feature history see [`docs/CHANGELOG.md`](../CHANGELOG.md).
> For per-ticket detail see [`docs/issues.md`](../issues.md).
> For the full phase breakdown see [`docs/requirements.md`](../requirements.md).

---

## Phase status

| Phase | Status |
|-------|--------|
| 0 — Project bootstrap | ✅ Complete |
| 1 — Skills restructure + dist CI | ✅ Complete |
| 2 — Per-skill versioning | 📋 Planned |

*Update this table as phases progress. Use ✅ Complete / 🔄 In progress / 📋 Planned / 🚫 Blocked.*

**Current test counts**: 0 automated tests; `make check` shell-syntax gate active.

---

## What's next

The next logical work, in priority order. Update at the end of every session.

*No open tickets — backlog is clear.*

---

## Recently closed

| Date | Ticket | Summary | Status |
|------|--------|---------|--------|
| 2026-12-25 | AISKL-009 | Replace commit-hash tracking in STATUS/issues templates and repo docs with status tracking | DONE |
| 2026-12-25 | AISKL-008 | Install Gemini CLI (`.gemini/skills/`, `~/.gemini/skills/`) and Antigravity (`.agents/skills/`, `~/.gemini/config/skills/`) as native skill dirs; auto-remove legacy `GEMINI.md` blocks | DONE |
| 2026-09-30 | AISKL-007 | Copilot install target now writes native skill dirs (`.github/skills/`, `~/.copilot/skills/`); legacy `copilot-instructions.md` block auto-removed | DONE |
| 2026-08-22 | AISKL-005 | Add vocal-ai skill (TTS generation + model/binary setup-update) | DONE |
| 2026-05-26 | AISKL-004 | Scope linguist-vendored per-skill (Claude + Cursor) | DONE |
| 2026-05-26 | AISKL-003 | Add per-skill VERSION + README; install no-op when version matches | DONE |
| 2026-05-26 | AISKL-002 | Move skills to skills/ + skills-dist CI branch | DONE |
| 2026-05-26 | — | ai-sdlc-bootstrap scaffold | DONE |

---

## Deferred — pull only when a specific need surfaces

*Add tickets here when they're explicitly de-prioritized rather than open.*
