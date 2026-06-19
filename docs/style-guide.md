# QCXIS Manual Style Guide

The goal: an operator understands *what a thing is and why they'd use it*, then
acts fast. Warm and human in the framing; lean and direct in the steps.

## Voice

Think helpful colleague, not robot and not marketer. Two modes, used in the
right place:

**Framing (section intros, explanations) — warm and benefit-aware:**

- **Talk to the reader.** Second person: "you'll see," "your profile."
- **Say what it is and why they'd use it**, before the steps. Lead each section
  with a one- or two-sentence plain-language intro.
  - Good: "My Record is your personal profile — contact details, payslips, and
    statements in one place."
- **A little warmth is fine** where it reduces anxiety ("if something looks
  wrong, contact HR and they'll fix it"). One sentence, not a paragraph.

**Steps (the actual procedure) — lean and imperative:**

- **Second person, imperative.** "Open **My Record**." Not "The user should open."
- **Present tense.** "The status changes to **Approved**." Not "will change."
- **One idea per step.** If a step has "and then," split it.

## Always avoid

- **"Allows you to" / "enables you to" filler.** Say what it does directly.
  - No: "Calendar view allows you to visualize your items on a calendar."
  - Yes: "Calendar view shows your items on a calendar."
- **Filler words:** "simply," "just," "please," "in order to," "as you can see."
- **Marketing tone.** Describe what the screen does, not how great it is. Warmth
  is about being human, not about selling.
- **Padding the steps.** Warm the intros, not the click-by-click instructions.

## Structure

- Lead each section with the warm what/why intro, then the lean steps.
- Use **numbered steps** for procedures, **bullets** for options/lists.
- One H2 (`##`) per major task. One H3 (`###`) per sub-step group if needed.
- Keep paragraphs to 1–3 sentences. White space is a feature.

## Formatting conventions

- **UI labels in bold**: the **Submit** button, the **Status** field.
- `Monospace` for values the user types or exact codes/IDs.
- Screenshots referenced as `![Alt text](../assets/screenshots/<module>/<file>.png)`
  placed immediately after the step they illustrate.
- Callouts: use a blockquote prefixed with **Note:**, **Tip:**, or **Warning:**.
  > **Warning:** This action cannot be undone.

## Terminology

- Use the exact terms from [glossary.md](glossary.md). Never invent synonyms.
- Be consistent: if it's a "record" on one page, it's a "record" on every page.
- Treat the **Apply** request-type names as proper nouns — **Leave**, **Timeoff**,
  **Overtime**, **Claims** — capitalized in headings and prose.

## What a good step looks like

> 1. Open the **Inspection** tab.
> 2. Select a record from the list.
> 3. Click **Approve**. The status changes to **Approved**.

Three verbs, three outcomes, zero filler.
