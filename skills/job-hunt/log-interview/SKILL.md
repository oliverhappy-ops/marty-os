---
name: log-interview
description: "Step 4 of a simple job-search loop, run after every interview or recruiter call. Trigger `log interview` with a transcript or notes. Cleans the transcript, saves it word for word, then, without being asked, writes an honest debrief (what landed, do more, do less, stop), re-scores how well the role fits the user, and logs every question that was asked, and how the user answered, into the question bank. `debrief interview` reruns the debrief on a call already logged; `log interview questions` catches up the question bank from earlier interviews. Next step: `prep interview` for the next stage, or `close role`."
---

# log-interview

**Model:** Sonnet, medium effort, is enough for the logging; the debrief is better on Opus.

> **Setup, for the person installing this**
> 1. Put this folder at `~/.claude/skills/log-interview/` (Claude Code).
> 2. It reads and writes Markdown files in `~/job-search/` (see `log-role` for the folder).
> 3. Record your interviews if you may ("Do you mind if I record this for my notes?") and
>    get a transcript from your tool. If the company says no recording or no AI, respect it:
>    notes typed straight after the call work too.
> 4. Type `log interview` and paste the transcript.

**Reads:** the role's folder, `me/priorities.md`, `me/facts.md`, `questions/` (never
`questions/_examples/`).
**Writes:** `roles/<company>-<role>/interview-s<n>.md`; files in `questions/`; the Outcome
on that round's prep page; the role's line in `pipeline.md`.

## Stage 1: gather

Ask in one go for anything missing: company, who it was with, date, the stage, and "How
do you think it went?" Number
stages the same way for every company so progress compares: `S1` is the first call with
anyone, then `S2`, `S3`; add "(final)" to the last. A call between stages is named for
what it was ("wash-up after S2"). **One role, one file:** a call that covered two roles
gets two files, each with the full transcript. If an earlier call was never logged, write
a one-line stub for it (`interview-s1.md`: date, who, "not logged") so the numbers hold.

## Stage 2: clean the transcript

- **Build from the transcript, never from the tool's summary.** Summaries drop and invent.
- Check every person, company and product name against a source (the brief, the invite,
  the email thread) and fix only what a source supports. Fix speaker labels only where the
  content makes it certain. Leave everything else as spoken.
- Record it: a numbered `## Transcript corrections` list (heard → fixed, source) and a
  numbered `## Uncertainties` list for the user to answer by number.
- Never block the log on a missing transcript: write the page from notes and mark it
  `Transcript pending`.

## Stage 3: write the interview file

`interview-s<n>.md`: the header (company, role, who, date, stage), then
`## Your thoughts`, `## Debrief`, `## What changed`, the corrections and uncertainties,
and the **full word-for-word transcript at the bottom** under `## Full transcript`. Update
the role's line in `pipeline.md` (stage and next step).

**What changed, and "Said live".** Note anything new (band, process, panel, office days).
List every figure the user said that differs from `me/facts.md` or from an agreed answer:
the next interviewer may probe it. Note the words the interviewer used for the problem and
the role, and propose resume wording that echoes them. Proposals only.

## Stage 4: the debrief (every interview, without being asked)

For a recruiter call, only if the user asks. Also runs alone as `debrief interview`.

**Voice:** supportive, encouraging, direct. Name what worked with the line that shows it,
then say plainly what to change. No hedging and no false comfort. Kind about the person,
honest about the answer.

**The user's own read comes first** (asked in Stage 1). Put their words under `## Your thoughts`, word for word, dated. Never paraphrase.

Then, under `## Debrief`:

1. **How you did:** a one-line verdict, then the evidence (how the interviewer engaged,
   the follow-ups, how it ended). Agree or disagree with the user's read, and say why.
   Then **Chance of progression: Very high, High, Unclear, Low or Very low**: how likely
   is the user to get to the next stage? Give the two or three moments that point each
   way. It is a guess from one side of the call, so say so, and never soften it or talk
   it up. Use Unclear only when the evidence really is mixed or thin.
2. **What landed:** three to five items, each with the line they actually said.
3. **Do more / Do less / Stop:** at most three each, each tied to a moment in the call.
   "Stop" is for breaches: an agreed answer broken, an unsourced figure, something on the
   don't-say list.
4. **What threw you:** which of the user's core questions it really was, and the agreed
   answer to fall back on.
5. **Ledger check:** every figure said live, checked against `me/facts.md` and the agreed
   Ideal answers. List breaches and unsourced figures.
6. **One thing to practise** before the next round.
7. **Role fit meter.** The user's priorities from `me/priorities.md`, weighted by their
   order (for five: 30, 25, 20, 15, 10). Score each 1 to 5 **before** the call (the brief's
   Role fit, then the last debrief's "after") and **after**, in a table: priority, before,
   after with ↑ ↓ =, and why it moved, quoting the interviewer. Mark signals as signals.
   Give the weighted percentage (the sum of weight × score ÷ 5) before and after, then
   propose **How much you want it: Strong yes, Yes, No or Strong no** for the user to
   confirm, and what would move it up or down a notch.

Whether to take the job is not decided here. Name it in one line; leave it with the user.

## Stage 5: log the questions (every stage call, without being asked)

The bank is one file per question in `questions/`: only questions really asked.

**A question file:**

```
---
prompt: Why have you had so many jobs?
category: Background
type: Career story
count: 3
companies: Larkfield, Penrose
last_asked: 2026-03-14
---
Status: Agreed 2 Mar 2026 (locked in prep-s2, Larkfield)

## Ideal answer
(The answer the user wants to give, inside 90 seconds.)

## Your answers by date
### 14 Mar 2026 · Penrose S1 (name)
- What they actually said, a line or two word for word
- About how long; what to fix
- Breach: (an agreed answer broken, if any)
```

| Category | Type |
|---|---|
| Product sense | Build, Measure, Diagnose, Decide |
| Background | Career story, Motivation, Logistics (pay, start date, where and how they work) |
| Experience | Leadership, Stakeholders, Delivery ("tell me about a time") |
| Domain | whatever fits the user's field |

1. **Extract.** From the cleaned transcript, list every real question the interviewer
   asked, as a short general prompt, with the user's answer: a one-line summary, the key
   line word for word, about how long it ran, and whether it stayed inside the agreed
   answer. Skip small talk, "any questions for me?" and one-fact questions ("how many
   users?"), which belong in the ledger check.
2. **Match on meaning, not exact words.**
   - A file exists: add a dated entry **directly under `## Your answers by date`, newest
     first**; add the company; set `last_asked`; recount `count` as the number of dated
     entries.
   - No file: create one, named for the prompt in a few hyphenated words. If the prep
     page holds a locked answer for it, that is the Ideal answer, status `Agreed`.
     Otherwise draft one in the right structure (STAR, or the product sense structure in
     `prep-interview`), status `Draft, not agreed`. An answer for one company only sits
     under `### By company`.
3. **Breaches** from the debrief go in that entry as a `Breach:` line, so the next mock
   opens with that question.
4. **Never overwrite an agreed Ideal answer** from an interview without a clear yes. Show
   old and new side by side. Never delete a question file.
5. **Close the prep:** on that round's `prep-s<n>.md`, fill `## Outcome` with a link to
   the interview file.

`log interview questions` runs this stage alone, over any earlier interview files that
no question file mentions yet. Show the plan first when it runs that way.

## Stage 6: report

One reply: the interview file; the debrief, with the chance of progression near the top;
one line per question (prompt, added or new);
then, as numbered decisions, any draft to lock and any agreed answer the interview suggests
changing. End with **Next: `prep interview` for S[n+1]**, or **Next: `close role`**.
