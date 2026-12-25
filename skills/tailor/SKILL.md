---
name: tailor
description: Tailor your resume bullets and draft a cover letter for a specific role. Reads the JD, mirrors its language against your resume without fabricating anything, and saves a cover letter file. Use when you say "/tailor", "/tailor <Company>", "tailor my resume for X", or "write a cover letter for X".
---

# Tailor resume + cover letter for a role

Goal: produce (1) **tailored resume bullets**, only where the JD needs them, rewritten to mirror the JD's
language and emphasis, and (2) **a cover letter** saved as a file, written in
your voice.

Keep it **simple and fast** — a single round-trip: read inputs → produce
outputs → done. No multi-step interrogation.

---

## Step 1 — Identify the role

The skill takes a company name as an argument (e.g. `/tailor Acme`).

- **If a company name was provided**, locate its role folder (e.g.
  `roles/<Company>/`). If it doesn't exist, list the folders you do have and ask
  which company was meant.
- **If no argument was provided**, list the role folders and ask which one.

Inside the folder, find the JD file (e.g. `<Company>.docx`, `JD.docx`, or
`<Role Title>.docx`). If there are multiple documents and none is obviously the
JD, ask which one it is. (No local folder? Ask for the JD to be pasted instead.)

## Step 2 — Read the inputs in parallel

Read these in one batch:

1. **The JD** — extract the role title, key responsibilities, required
   qualifications, and nice-to-haves. Note the company's distinctive language
   (e.g. "customer obsession," "ship fast," any named values).
2. **Your resume** — the most recently modified resume file you keep for this (a
   PDF or doc). Read every page and pull the full bullet list across roles.
3. **A voice/style guide (optional)** — if you keep a `style-guide.md` for how
   you write (greetings, sign-off, tone), read it so the cover letter sounds
   like you. Skip silently if absent.
4. **Company notes (optional)** — if you keep a `company-notes/<company>.md`,
   read it to sharpen the letter with recent product/eng work you can reference.

## Step 2b — Map existing coverage before calling anything missing

Before drafting a single bullet, read the resume end to end and build a coverage
map across **every** section: summary, highlights, each role's bullets, and the
skills line. The strongest match for a JD term often sits in an older role you
were not looking at.

A JD term is **already covered** when the resume conveys it anywhere, in any
wording. "Drove cross-team dependencies" covers "dependency management." Only a
term with no equivalent anywhere is genuinely missing. Judging section by section
is what produces suggestions for things the resume already says one role down.

## Step 3 — Tailored resume bullets (output)

Pick the bullets from your existing resume that map most directly to the JD's
top responsibilities **and** would gain from a change. For each:

```
**1. <One-line label for the requirement this addresses>**
- Original: <verbatim resume bullet>
- Tailored: <rewritten bullet>
- Why: <which JD line this lands>
- Replaces: <verbatim donor line, or "none, in-place edit">
```

**Rules:**
- **Never fabricate** metrics, tech, or scope. Same scope, same numbers — just
  reframed. If the JD wants experience you don't have, pick a different bullet.
- Mirror the JD's vocabulary (if it says "drive cross-functional execution,"
  favor "drive" and "cross-functional" over "manage" and "coordinate").
- Lead each bullet with the strongest **verb + outcome**, not the context.
- **Give every metric its comparison baseline.** "Cut defect escape rate 40%" is
  bare; "cut defect escape rate 40% versus the prior release" can be sized. Add a
  baseline only when the resume supports it. Otherwise keep the bare number and
  flag it. Never invent one.

**Treat a full resume as full. Every suggestion is a swap, not an addition.**

- **Propose only what is genuinely required.** "No change needed here" is a
  correct answer. Two changes that matter beat eight that show work.
- **Prefer a word-level edit inside an existing bullet.** It costs no space.
- **Any new line names the line it replaces.** Without a named donor, the
  suggestion can't be used without breaking the page count.
- **Check the swap doesn't lose coverage.** List the JD keywords the old line
  carries that the new one doesn't. If coverage drops on balance, don't propose it.
- **Choose donors in this order** (edit to taste): bullets with no outcome,
  oldest roles, short-tenure roles. If you have a highlights or key-programs
  section, protect it: when it shares a metric with a role bullet, trim the role
  bullet.
- **Clear a value bar.** A new or swapped bullet should add at least **3** new JD
  keywords or close a requirement that is fully missing. In-place word edits are
  exempt.
- **Screen for duplicates.** If a proposed bullet repeats an existing one's verb,
  scope and metric, fold its keywords into the existing bullet instead.

## Step 3b — Evaluate the summary (always)

Always **evaluate** the resume's **Summary** against the JD — the reader hits it
first, and the JD's bullseye keyword is often missing from it. Propose a rewrite
only when it misses the JD's top theme. If it already leads with that theme, say
so and go to Step 4. Otherwise:

- Show the **current summary** verbatim.
- Show a **tailored summary** that reweights your existing facts to lead with
  the JD's top theme — same numbers, nothing invented.
- Call out **what changed and why** in 2–4 lines.
- If the tailored version runs long, offer a trimmed variant.

## Step 4 — Draft the cover letter and save it

Write ~250–350 words in your voice:

1. **Opening (2–3 sentences)** — warm, specific to the company. Reference
   something concrete (from the JD or company notes) — never generic ("I'm
   excited to apply for the X role at Y").
2. **Middle (1–2 paragraphs)** — the single most relevant thread from your
   resume that maps to the role's biggest ask, with one concrete metric. Then a
   shorter beat connecting a second thread to a secondary requirement.
3. **Close (2–3 sentences)** — what you want in the next role (framed as impact,
   not titles) and a soft call to talk.
4. **Sign-off** — per your style guide.

**Voice rules:**
- Warm and specific, not transactional. No corporate-speak ("synergy,"
  "leverage," "passionate about disrupting"). Short sentences.
- Don't open with "I am writing to apply for…" — lead with something specific
  about the company.
- The concrete example carries its comparison baseline, same rule as the bullets.
- Never fabricate. Frame your closest adjacent experience honestly rather than
  claiming experience you don't have.

**Save** the letter as a file in the role folder (e.g. `Cover Letter.docx` or
`.md`). If one already exists, ask before overwriting.

## Step 5 — Summarize (chat)

Two or three sentences:
- Confirm the saved file path.
- Flag any **honest gaps** between your resume and the JD to be ready for in an
  interview (e.g. "JD wants 5+ years of direct people management; your resume
  shows program leadership without direct reports — be ready for that").
- Don't pad.

---

## What NOT to do

- Don't ask for the JD to be pasted if it's already in the folder — read it.
- Don't write a separate "tailored resume" file. Bullets go in chat to copy into
  whatever resume version you're editing.
- Don't invent quotes, awards, or metrics.
