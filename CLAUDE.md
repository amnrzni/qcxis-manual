# QCXIS System Manual — Project Guide

This repo produces **end-user manuals** for the modules of the QCXIS system, in
Markdown, using an agentic draft → review → edit → finalize workflow with a
human (the repo owner) in the loop at every gate.

## Audience & voice

Manuals are written for **end users / operators** — people using QCXIS to do
their job, not configuring or building it. Voice is **minimalist**: short
sentences, task-first, no filler. See [docs/style-guide.md](docs/style-guide.md).

## Directory map

| Path | What lives here |
|------|-----------------|
| `manuals/` | Finalized, approved manuals. One file per module. |
| `working/` | In-progress drafts. Promoted to `manuals/` only after owner sign-off. |
| `assets/screenshots/<module>/` | Input screenshots for each module. |
| `templates/` | The manual template every draft starts from. |
| `docs/style-guide.md` | The minimalist house style. |
| `docs/glossary.md` | Canonical QCXIS terminology. Use these terms exactly. |
| `docs/lessons-learned.md` | **The guardrails.** "What not to do," grown from owner feedback. |
| `.claude/agents/` | The drafter / reviewer / editor subagent definitions. |

## The workflow (one module at a time)

1. **Intake** — Owner provides screenshots (in `assets/screenshots/<module>/`)
   and a rough flow. Orchestrator confirms scope and module name.
2. **Draft** — Spawn `manual-drafter` → writes `working/<module>.md` from the
   template, style guide, glossary, and lessons-learned.
3. **Review** — Spawn `manual-reviewer` → returns a structured issue list
   (read-only; does not edit).
4. **Edit** — Spawn `manual-editor` → applies the review to `working/<module>.md`.
5. **Owner review** — Owner reads and points out rework.
6. **Capture** — Orchestrator records every rework point in
   `docs/lessons-learned.md` so future agents never repeat it. **This step is
   not optional** — it is how the system evolves.
7. **Finalize** — On owner sign-off, move the file to `manuals/`.

## The evolving guardrail (most important rule)

`docs/lessons-learned.md` is the memory of the project. **Every manual subagent
must read it before working, and the orchestrator must append to it whenever the
owner asks for rework.** Each entry is a concrete do/don't with the reason. When
the owner says "I don't like X" or "redo Y," that becomes a permanent rule.

## Orchestrator notes

- Keep the human in the loop at gates 1, 5, and 7. Do not finalize without
  explicit sign-off.
- One module = one draft file = one screenshot folder. Keep them named alike.
- Prefer running draft/review/edit as the dedicated subagents in `.claude/agents/`
  so the guardrails are applied consistently.
