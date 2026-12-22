---
name: log-role
description: "Step 1 of a simple job-search loop, and its last step. `log role` takes a live job (an advert, a recruiter's brief or a first-call transcript) and gives a verdict before any time is spent on it: the company in plain English, a do no harm check, and a two-way fit score (how the user looks to them, how the role looks to the user) with moves that would improve the fit. It answers in the conversation first, then saves a role brief and a pipeline line. Nothing is built, nothing is sent. `close role` ends a role after an offer, a no or a withdrawal and turns what happened into lessons. Use it whenever the user shares a new role or asks whether a company is worth it. Next step: `apply role`."
---

# log-role

**Model:** best on Opus, high effort (research and judgement). It runs on any model.

> **Setup, for the person installing this**
> 1. Put this folder at `~/.claude/skills/log-role/` (Claude Code).
> 2. Everything is kept as Markdown files in `~/job-search/`. Copy `job-search-template`
>    from the job-hunt folder to `~/job-search`, or let this skill make it on the first run.
> 3. Fill in `me/facts.md` (what you have done, with numbers you can stand behind) and
>    `me/priorities.md` (what you want from a job, in order). The quickest way: give Claude
>    your resume and type `interview me about my career`.
> 4. Type `log role` and paste the advert or the recruiter's email.

## The loop

| Step | You type | Skill | Runs |
|---|---|---|---|
| 1 | `log role` | `log-role` | once per role |
| 2 | `apply role` | `apply-role` | once per role |
| 3 | `prep interview` | `prep-interview` | every stage |
| 4 | `log interview` | `log-interview` | every stage |
| End | `close role` | `log-role` | once per role |

## The folder

Use `./job-search/` if the current project has one, otherwise `~/job-search/`. If neither
exists, offer to create `~/job-search/` with these files, empty but for their headings.

| File | What it holds | Written by |
|---|---|---|
| `me/facts.md` | The ledger: contact details, roles, dates, numbers, each with where it comes from | the user, `interview me` |
| `me/priorities.md` | What the user wants, in order; pay floor; location; what to avoid | the user |
| `me/stories.md` | The story library: one heading per story, told as Situation, Task, Action, Result | `interview me`, `prep interview` |
| `me/lessons.md` | What past roles taught about how the user applies and interviews | `close role` |
| `me/resume-master.md` | The standing resume every tailored one starts from | the user, `apply role` |
| `pipeline.md` | One row per role: role, stage, next step, due, applied, notes | every skill |
| `questions/` | The question bank: one file per question really asked. `_examples/` holds samples: never read or count them | `log interview` |
| `roles/<company>-<role>/` | `brief.md`, `resume.md`, `prep-s1.md`, `interview-s1.md` and so on | each step |
| `outreach/` | One file per recruiter | `recruiter outreach` |

## Rules for every step

- **Facts come from `me/facts.md`.** Never invent or round a number. A claim with no row in
  the ledger is flagged, not used.
- **Only `confirmed` rows are used.** A row marked `said` or `to confirm` goes to the user
  to confirm first.
- **Names and dates.** A role's folder is the company and a short role name, lower case
  with hyphens (`larkfield-driver-tools`). Use today's date; ask if it isn't known.
- **Nothing is sent to anyone.** The user reviews and sends.
- **The answer comes first, in the conversation.** Files are the record, not the delivery.
- Say plainly when a source is weak, when a page could not be opened, or when nothing was
  found.

## `log role`

**Stage 0: load.** Read `me/priorities.md`, `me/facts.md`, `me/stories.md` and
`pipeline.md`. If an earlier role in `roles/` is in the same sector, read its brief and its
interview files for what landed and what went wrong.

**Stage 1: intake.** Gather what the user points at: advert, recruiter's email, call
transcript. Pull out the role facts: company, title word for word, who is hiring and what
each cares about, pay band, location and office days, the process, deadlines, and any
"what they really care about" list. When a recruiter says the advert is generic, **the
recruiter's brief outranks the advert**; say so. Flag names in a transcript that look
mis-heard instead of repeating them.

**Stage 2: research.** Web search plus the company's own pages, filings and press. Open
with `## [Company] in plain English`, so the user could explain the company after one read:

1. What they actually do: who pays them, for what, and how they make money.
2. Customers and products.
3. Size, ownership and money: founded, owner, headcount, revenue or funding.
4. What they have said they are doing next (last 12 months), each item dated and sourced.
5. What that means for this team and role. Label it as your read, not their statement.
6. One risk worth knowing.
7. The role in plain English: what the job is, day to day.

**Stage 2b: do no harm check.** Is this a good place to put a working life? Four checks,
with sources and dates: the business (who it affects, how it makes money, lawsuits,
layoffs); the founders and leaders (track record, how they have treated staff); the owners
and funders (what they are known for); ethics in practice (what they say against what the
evidence shows, and anything in `me/priorities.md` the user wants to avoid). Rate it
**Net positive, Neutral, Concern or Blocker** and say what would change the rating. Mark
allegations as allegations. The rating sits beside the fit scores, not inside them.

**Stage 3: fit, both ways.**

- **Candidate fit (you to them).** Five to eight criteria from the recruiter's list and the
  advert's must-haves, weighted to 100. Score each 0 to 5 **with evidence**: a row in
  `me/facts.md` or a story. No evidence, no score above 2, however plausible it sounds.
  Give the weighted percentage.
- **Role fit (them to you).** The criteria are the user's own priorities from
  `me/priorities.md`, weighted by their order (for five: 30, 25, 20, 15, 10). Score each
  1 to 5, halves allowed. Pace and hours count inside whichever priority covers home
  life, not only office days. An unknown (pay not yet given) scores 3 and is named as
  unknown. `log interview` re-scores this after every round, the same way.
- Each percentage is the sum of weight × score ÷ 5.
- Never inflate a score to encourage. A 3 with a clear fix is worth more than a kind 4.

**Stage 4: improve the fit.** Three lists, each item doable before the next round:
**Reframe** (evidence the user has that the resume hides), **Create** (cheap proof worth
making: a demo, a teardown, a short write-up), **Confirm** (claims this role needs that
the ledger doesn't yet support). The lowest-scoring Candidate fit criterion is where a
sharp interviewer will dig: give it a Create item, to be done before the first interview
with the hiring manager, and never drop it for time.

**Stage 5: reply, then log.** The reply opens with one line, **Fit: Strong yes, Yes, No or
Strong no**, and a short reason. The word is a judgement on both scores and the do no harm
rating together, not a formula; as a guide, both scores above 75% is a Strong yes, and
either below 50%, or a Blocker, is a No. Then the primer, the do no harm rating, both score tables,
and the three most useful fit moves. After that:

- Write `roles/<company>-<role>/brief.md` with all of the above.
- Add or update the role's row in `pipeline.md`: role `<Company> – <Role>`, stage
  `To apply`, next step, due date.
- End with the next step: **Next: `apply role`** on a yes; on a no, **`close role`** or
  park it (`On hold`).

## `close role`

Run it once the outcome is final: accepted, declined, a no from them, withdrawn, or no
response. An offer still on the table is not closed yet.

1. **Read first, then ask once.** Read the brief, the prep and interview files, so the user
   isn't asked for what is already written down. Then ask in one go for what is missing:
   the outcome, the reason in the user's own words, any feedback the company gave (word
   for word, with who said it and when).
2. **Show the plan, then write.** Pipeline line: stage `Accepted`, `Rejected`, `Withdrawn`
   or `No response`, with the date and the reason. Add `## Outcome` to `brief.md`: the
   result, the reason, the feedback word for word, Candidate fit at the first look, and
   Role fit at the first look against the last debrief's.
3. **Lessons, as proposals.** The user's own read first ("What would you do differently?"),
   word for word. Then up to five lessons from the feedback and the debriefs, each as
   `what happened → the rule → where it goes`: `me/lessons.md` for how the user applies
   and interviews (`prep interview` reads it), `me/priorities.md`, or a question's Ideal
   answer. Write only what the user approves.
4. **On an accept:** list every other live role in `pipeline.md` and offer a short
   withdrawal note for each, as drafts. Never send them.
5. **Next:** `log role` on the next one.

## Before handing over

The do no harm check cites sources and separates fact from allegation. The two scores carry
the right labels. No Candidate fit criterion without evidence scores above 2. The reply
opens with the verdict in words and ends with the next step.
