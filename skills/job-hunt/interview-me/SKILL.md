---
name: interview-me
description: "Pull-style interview: Claude asks the user questions, one at a time, to draw out the stories, facts and know-how only they have, then plays back what it heard before anything is researched, drafted or built. Trigger `interview me` or `interview me about [topic]`. Use it to build a facts ledger and a story library from scratch (`interview me about my career`), at the start of any piece of work, and when another skill hits a gap only the user can fill: `prep interview` calls it for an empty story slot, a weak fit area with no proof, or a draft answer that needs a real example. Keeps the user's answers word for word. Not a mock interview (that lives in `prep interview`)."
---

# interview-me

**Model:** best on Opus, high effort. When another skill calls it mid-session, carry on
with that session's model.

> **Setup, for the person installing this**
> 1. Put this folder at `~/.claude/skills/interview-me/` (Claude Code).
> 2. It works on its own with no files at all. With the job-search set, it writes to
>    `~/job-search/me/facts.md` and `~/job-search/me/stories.md` when you say yes.
> 3. Type `interview me about my career` (have your resume to hand), or
>    `interview me about [anything]`.

Pull, not push. Claude asks, the user talks. The best parts of someone's work are often
things they know but wouldn't think to write down; good questions bring them out.

## Two ways in

| Way in | Trigger | Questions | Ends with |
|---|---|---|---|
| A. On its own | `interview me` / `interview me about [topic]` | 8 to 10 | Playback, then wait for "go" |
| B. Called by a skill | The caller's handoff | A budget per gap | Playback per gap, then back to the caller |

## A. On its own

### Step 1: the brief

Fill this from what is already in front of you (the conversation, attachments, the
`job-search` folder). Show it in a few short lines, with each gap marked `?`:

1. **Goal:** what this is for.
2. **Who it's for:** the audience now, and later if it grows.
3. **What exists:** a resume, notes, earlier work.
4. **Why it matters:** the decision or outcome it supports.
5. **What good looks like:** an example.
6. **What bad looks like:** one example.
7. **Now and later:** what's in scope now.
8. **Output:** format, length, where it ends up.

Don't ask the user to fill the brief in. The gaps become the first questions.

### Step 2: the interview

- **One question at a time.** Wait for the answer. Short questions, everyday words.
- **Gaps first, then broad to deep.** Go deeper where answers are thin, surprising or
  don't add up.
- **Push for the real thing.** When an answer is vague, ask for a real case: who, when,
  what they did, what changed, the number. "Can you give me one time that happened?"
- **Follow their energy.** If an answer opens something bigger than the next planned
  question, follow it.
- **Don't lead.** Never put words in their mouth or offer the answer inside the question.
  Never invent or round a number.
- **No advice, no drafting** during the interview. That comes after "go".
- **Budget:** 8 to 10 questions. "Enough" ends it early; "keep going" adds more.

### Step 3: playback

1. Five bullets of what you heard, in their words where you can.
2. The gaps still open, and anything that contradicts something else they said.
3. Ask "Is that right? Say 'go' when it is." Fix what they correct. Then wait for "go"
   before any research, drafting or building.

### Step 4: hand on

Say what happens next. Their answers go into any record word for word; the playback is
only a summary.

## Career mode: `interview me about my career`

First-time setup for the job-search set. It has its own shape, so skip Step 1 (the goal
is known) and the 8 to 10 budget.

- **The folder:** `./job-search/` if the current folder has one, otherwise
  `~/job-search/`. If neither exists, offer to create it (the layout is in `log-role`).
- Read the resume if there is one. Take dates and titles from it; ask only for what is
  missing, including, in one line each, why each role ended.
- **One role at a time, newest first, up to four questions a role:** what they owned; the
  result they are proudest of; the number behind it and where that number can be checked;
  one thing that went wrong. The two newest roles get all four. Older roles get one or
  two. "Enough" ends it; say which roles weren't covered.
- Playback as in Step 3, ending "Say 'go' when that's right."

After "go", offer to write, and write only on a yes. Fill the template files in place:
keep their headings, add rows, never overwrite a row that is already there.

- `me/facts.md`: one row per claim (role, claim, number, when, where it comes from,
  status), and the roles and dates table. Only what they said or what the resume shows.
  Status is one of: `confirmed` (they named where it can be checked), `said` (stated,
  no source named yet), `to confirm` (they weren't sure).
- `me/stories.md`: one heading per story, told as Situation, Task, Action, Result, in
  their words. A story needs all four parts: write a missing part as `GAP` and list it in
  the playback. A one-line result with no story goes in `facts.md` only. Tag each story
  with the questions it suits, from: a trade-off, something that went wrong, influence
  without authority, delivery under a deadline, starting something new, a disagreement.

## B. Called by another skill

The caller passes a handoff:

- **Topic** and the **gaps**, numbered (for example "story slot 3: something that went
  wrong").
- **What good looks like** for each gap (for example a STAR story with one number from
  the ledger).
- **Interview stage**, so the budget can be set.
- **Where the answers land** (the caller writes them, not this skill).

Then:

1. Say in one line which gaps you'll ask about and how many questions each gets.
2. Run Step 2 on each gap in turn, inside its budget.
3. After each gap, a short playback: their answers word for word, one line on what it
   gives ("a STAR story for slot 3, result: 40% fewer tickets"), and what's still missing.
4. When the gaps are done, hand back: "Back to [caller]". The caller writes the answers.

### Budget (called from `prep interview`)

Questions per gap, by the stage of the interview being prepped:

| Stage | Per gap |
|---|---|
| First and second calls (recruiter, first screen) | 2 |
| Middle rounds (hiring manager, team) | 3 |
| Final, panel or case round | 4 to 5 |

The user can always say "enough" or "more". A caller with no stage gets 3 per gap.

## Rules

- Every number or label carries a few words of description, never bare.
- Their answers are kept word for word. Fix only what a source supports, and list each fix.
- On its own, it writes nothing without a yes. When called, the caller writes.

## Not this skill

- **A mock interview** (Claude plays the interviewer and scores the answers): the dry run
  in `prep interview`.
