# ai-skills — Feature & Issue Tracker

> **Single source of truth for all planned, in-progress, and recently completed work.**
>
> This file lives in the repo so AI agents can read it without any external system access,
> and every status change is committed alongside the code that caused it.

---

## How to use this file

**Human**: Add new issues at the bottom of the Open section. Set priority, write acceptance criteria. No need to assign — just set status to `IN PROGRESS` when a session starts on it.

**AI Agent**: Before starting a session, scan this file for the highest-priority `OPEN` issue that matches the session goal. Update the status to `IN PROGRESS` (with the session date) when you begin. Mark `DONE` and move to "Recently closed" when complete. Add any new issues you discover (bugs, missing tests, follow-up work) during the session.

---

## Status legend

| Status | Meaning |
|--------|---------|
| `OPEN` | Ready to work on, not yet started |
| `IN PROGRESS` | Actively being worked on — note session date |
| `BLOCKED` | Cannot proceed — reason and blocker recorded |
| `DONE` | Complete and committed |
| `REJECTED` | Will not implement — reason recorded |

## Priority legend

| Priority | Meaning |
|----------|---------|
| **P0** | Blocking — nothing else should be worked on until resolved |
| **P1** | High — next logical thing to do in the current phase |
| **P2** | Medium — important but not urgent; can wait one session |
| **P3** | Low — nice to have; do it when there's slack |

---

## Ticket ID convention

Tickets use the prefix `AISKL-NNN`, numbered sequentially (e.g. `AISKL-001`, `AISKL-002`). When closing, reference the ticket ID in the commit message: `feat(scope): aiskl-042 add retry logic`.

---

## Open Issues

*No open issues.*

---

*Add new tickets below this line. Use the same format: heading with ID · priority · status · brief category; then bold one-line title; then acceptance criteria as checkboxes; then notes.*

---

## Recently closed

| Date | Ticket | Title | Status |
|------|--------|-------|--------|
| 2026-12-25 | AISKL-009 | Replace commit-hash tracking in STATUS/issues templates and repo docs with status tracking | DONE |
| 2026-12-25 | AISKL-008 | Install Gemini CLI & Antigravity skills as native skill dirs and auto-remove legacy `GEMINI.md` blocks | DONE |
| 2026-09-30 | AISKL-007 | Install Copilot skills as native skills (`.github/skills/`, `~/.copilot/skills/`) instead of `copilot-instructions.md` | DONE |
| 2026-08-22 | AISKL-005 | Add vocal-ai skill (TTS generation + model/binary setup-update) | DONE |
| 2026-05-26 | AISKL-004 | Scope linguist-vendored per-skill (Claude + Cursor) | DONE |
| 2026-05-26 | AISKL-003 | Add per-skill VERSION file + README; install no-op when version matches | DONE |
| 2026-05-26 | AISKL-002 | Move skills to skills/ + skills-dist CI branch | DONE |
| 2026-05-26 | AISKL-001 | Scaffold placeholder — superseded by AISKL-002 and AISKL-003 | REJECTED |
| 2026-05-26 | — | ai-sdlc-bootstrap scaffold | DONE |

*When a ticket is closed: move it to this table, set status to `DONE`, and remove it from the Open section. Keep the last ~20 closures here; archive older ones to `docs/CHANGELOG.md`.*
