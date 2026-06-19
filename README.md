# qcxis-manual

End-user system manuals for the **QCXIS** system modules, written in Markdown via
a human-in-the-loop agentic workflow (draft → review → edit → finalize).

## Layout

- `manuals/` — finalized, approved manuals (one per module).
- `working/` — drafts in progress.
- `assets/screenshots/<module>/` — input screenshots per module.
- `templates/` — the manual template.
- `docs/` — style guide, glossary, and the evolving lessons-learned guardrails.
- `.claude/agents/` — the drafter / reviewer / editor subagents.

## How it works

See [CLAUDE.md](CLAUDE.md) for the full workflow. In short: drop screenshots and a
rough flow, and the orchestrator drives the subagents to draft, review, and edit
the manual. Owner feedback is captured in `docs/lessons-learned.md` so the system
gets better with every module.