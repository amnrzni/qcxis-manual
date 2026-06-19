# Lessons Learned — Guardrails ("What Not To Do")

This is the evolving memory of the project. **Every manual subagent reads this
before working.** The orchestrator appends a new entry every time the owner asks
for rework, so the same mistake is never made twice.

## How to read this

Each rule is a concrete **Don't** with the **reason** and, where useful, the
**Do instead**. Newest at the top of its section. Keep entries short.

## Format for new entries

```
### <short title>
- **Don't:** <the thing to avoid>
- **Do instead:** <the correct approach>
- **Why:** <what the owner said / the reason>
- _Added: YYYY-MM-DD — from <module> review_
```

---

## Content & accuracy

### Describe every metric/element on a card or panel — not just the obvious one
- **Don't:** summarize a multi-part card by its most prominent piece (the first HRMS draft called Today's Attendance "a donut showing who's present," missing that it has two metrics — Total working and Total clocked in — plus an On time / Absent / Not-yet-in breakdown).
- **Do instead:** enumerate each distinct number, chart, and breakdown the card actually shows.
- **Why:** review caught the card under-described; operators rely on knowing what every figure means.
- _Added: 2026-06-19 — from HRMS review_

### Examine the screenshot before marking detail as an unreadable TODO
- **Don't:** punt with `TODO (owner): too low-res to read` when the detail is legible on closer inspection (the Setup Completion checklist items were readable but were marked unknown).
- **Do instead:** zoom/look carefully first; only raise a TODO for genuinely missing or ambiguous behavior, not for legible on-screen text.
- **Why:** unnecessary TODOs create owner busywork and slow finalization.
- _Added: 2026-06-19 — from HRMS review_

### Use exact UI labels, including state/toggle text
- **Don't:** guess a control's label or assume its default state (the draft wrote "Clock In" when the screenshot showed "Clock out (in at 11:47 AM)" — a toggle reflecting the user's current state).
- **Do instead:** copy the label verbatim from the screenshot and note when a control toggles between states.
- **Why:** wrong labels mislead operators and signal the manual wasn't checked against the real screen.
- _Added: 2026-06-19 — from HRMS review_

## Style & voice

### Warm framing, lean steps — not clipped command-voice
- **Don't:** write the whole manual in terse, command-only voice ("Open My Record. The page is read-only."). It reads like a checklist, not a guide.
- **Do instead:** lead each section with a warm, plain-language intro saying what the thing is and why you'd use it, *then* give lean imperative steps. Talk to the reader ("you'll see…").
- **Why:** owner reviewed the first HRMS draft and the phrasing didn't sit well — too robotic. Reference voice: monday.com help center (warm, second-person, benefit-aware), but trimmed.
- _Added: 2026-06-19 — from HRMS review_

### Never use "allows you to" / "enables you to" filler
- **Don't:** "Calendar view allows you to visualize your items on a calendar."
- **Do instead:** "Calendar view shows your items on a calendar." State what it does directly.
- **Why:** owner liked monday.com's warmth but this construction is padding; warmth should not mean wordiness.
- _Added: 2026-06-19 — from HRMS review_

## Structure & formatting

_No entries yet._

## Process

_No entries yet._
