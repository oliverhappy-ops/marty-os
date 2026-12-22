---
name: prep-interview
description: "Step 3 of a simple job-search loop, run again before every interview stage. Trigger `prep interview` (also `interview prep`, \"prep me for [company]\", \"drill me for [company]\"). Reads the role brief and every earlier round, researches the interview loop with honest evidence labels, proposes a plan, runs a mock interview with a scorecard at the end, drills the user one question at a time (STAR inside 90 seconds, or a product sense structure), and writes a prep page with a one-line cue card per question to keep open during the interview. Locked answers go back into the question bank. Interactive: the user is always present. Next step: `log interview`."
---

# prep-interview

**Model:** best on Opus, high effort. It runs over many turns (a mock, then a drill).

**Credit:** the idea of researching and prepping for interviews with AI was inspired by
[James Gunaca](https://www.jamesgunaca.com)'s interview tools for
[Product Sphere](https://productsphere.co).

> **Setup, for the person installing this**
> 1. Put this folder at `~/.claude/skills/prep-interview/` (Claude Code).
> 2. It reads and writes Markdown files in `~/job-search/` (see `log-role` for the folder).
> 3. It works best once `log role` has written a brief for the job, and it gets better
>    every round as `log interview` fills your question bank (`questions/`).
> 4. Type `prep interview`, name the company, and say who you're meeting and when.

**Reads:** the role's folder (brief, earlier prep and interview files), `questions/`
(never `questions/_examples/`), `me/stories.md`, `me/facts.md`, `me/lessons.md`.
**Writes:** `roles/<company>-<role>/prep-s<n>.md`, where n is the stage being prepped
(`S1` is the first call with anyone); the Ideal answer in a `questions/` file when the
user locks one; new stories in `me/stories.md`, on a yes; the role's row in `pipeline.md`
(stage and the interview date).

## Stage 1: read, in this order

1. The role's row in `pipeline.md`, `brief.md` (research, fit scores, improve the fit)
   and `me/lessons.md`. Is the brief's Create item for the weakest criterion done? If
   not, it leads the plan.
2. Every earlier `interview-s*.md` for the job. The last interviewer's own words say what
   matters to them.
3. Every earlier `prep-s*.md`. Carry forward what still holds by linking, not copying.
4. What the recruiter supplied: the brief, the advert (the brief wins), process notes.
5. **Breaches:** every `Breach:` line in `questions/` from this job's interviews and the
   last two interviews anywhere. These questions open the mock.
6. **Loop research**, once per company: what the interview stages are and what each tests.
   Search the advert and brief first, then the company's own pages, then candidate
   reports from the last few years. Label every claim **Official** (the company said it),
   **Reported** (a candidate said it: source and year), **Inferred** (our guess) or **You
   told us**. Never pass an inferred question off as reported. Give the picture a
   confidence of 1 to 5 and turn the biggest unknown into one question for the recruiter.

## Stage 2: propose the plan

Show it in the conversation and wait for a yes before writing anything:

1. **What they want,** in two or three plain sentences.
2. **Where we are:** rounds done, what was said, what is open.
3. **The question list:** the recruiter's brief and the process; questions already asked
   in earlier rounds; the role. Always include the core set: every file in `questions/`
   with `count` of 3 or more, whatever the role, plus "tell me about yourself", "why this
   company" and the user's hardest standing question (a gap, short tenures, why they
   left). Show whether an Ideal answer exists for each. The weakest Candidate fit
   criterion from the brief comes first.
4. **Story slots:** the five stories this role needs (for example: a trade-off with
   engineering, influence without authority, something that went wrong), each mapped to a
   story in `me/stories.md`. Flag empty slots and offer `interview me` to fill them; its
   answers go on the prep page word for word, and into `me/stories.md` on a yes.
5. **Centrepiece case:** the role's core problem, to be worked as a case.
6. **The mock:** who Claude will play, and for how long.

## Stage 3: the prep page

Write `prep-s<n>.md` as a draft now; fill the dry run table and the locked answers after
Stage 4. Bullets and arrow chains, not paragraphs. One line per idea.

1. **Header:** date, time, format, who, the round, the stance for the call.
2. **Interview loop:** one summary line (confidence, top unknown, recruiter question), then
   one card per stage: what to expect, the evidence label, the source.
3. **Cue card:** the opening line; the rule (below); then one numbered arrow line per
   likely question, `question: start here → example → result`. Money last, marked "only
   if they ask".
4. **Story slots:** `slot → story` or `slot → GAP`. For each story, be ready to say what
   you decided, what else you considered, what changed, what you'd do differently.
5. **About the interviewer:** five to eight bullets, each ending with what it means for your answers.
6. **What they want,** and what this level adds over the one below.
7. **Increase the fit:** `weak area → the example that answers it`.
8. **Centrepiece case:** up to five arrow lines: the problem and what it costs today, what
   you'd build, how you'd roll it out safely, how you'd prove it worked. Plus "what would
   change my mind".
9. **Dry run (mock):** the scorecard table from Stage 4.
10. **Draft answers:** one heading per question, 45 to 80 seconds each, in the user's voice.
11. **Questions for them** (pick three), with the one that tests the user's own fit flagged.
12. **Numbers and don't-say:** figures to get right; things not to say.
13. `## Outcome` (filled by `log interview`) and `## Locked in the drill`.

## Stage 4: mock, then drill

**The mock comes first, every time.** Recall should be instant, so thinking goes into
applying the answer to their business.

- Speak as the named interviewer, using what is known about them. Label each turn
  (`**Sam (mock):**`). Stay in role: no hints, no feedback, no coaching until the end.
- Order: breaches first, then the core set, then the role questions. At most two
  follow-ups per question, off what the user actually said. For every story, use at least
  one of three probes: who did the work, why it was prioritised, what you decided and what
  it changed.
- Time every answer quietly (words divided by 150 gives minutes). "end mock" stops it.
- **Scorecard at the end,** one row per question: time; which STAR parts were missing; 1
  to 5 for framing, judgement, depth and numbers (an unsourced number scores no higher
  than 2); four yes-or-no checks (did the first sentence answer the question, does the
  story fit what the question tests, are the people named first, does it land the core
  theme); anything volunteered that wasn't asked; pass or fix; the one-line
  fix. Then the top three fixes, worst first, drilled straight away.
- **Quick dry run** when time is short: cue line only, answer from memory, time it, pass
  or fix. The table then holds only question, time, pass or fix, and the fix.

**The drill,** one question at a time:

- **The user answers first, cold.** Hold your version back until they have.
- **Answer like a Roman, not a Greek.** Answer the question first, then give the detail.
- **Feedback in the same shape every time:** what is good (keep it); what to fix (length,
  hedges, facts against the ledger); a tight version they can adapt, with its speaking
  time; a one-line cue card.
- **STAR inside 90 seconds, every answer.** Situation and Task in a line or two, Action
  (up to three things), Result with a number from the ledger where the story has one.
  Then stop: no question back to the interviewer. Over 90 seconds is the first fix.
  "Tell me about yourself" isn't a story: now, before, why this role, in the same time.
- **Product sense cases use their own structure, not STAR.** Name the type, play the
  question back, say the steps, ask "Does that sound okay?", then go step by step.

  | Type | When | Steps |
  |---|---|---|
  | Build | design or improve a product | Ask (new, or improve?), Who, Pain, Pick, List, Choose, Wrap |
  | Measure | goals and success metrics | Ask (how does it make money?), Who, Why, Journey, List, Choose, Wrap |
  | Diagnose | a number moved | Ask, Check (is it real?), Inside or outside, Narrow it down, List, Choose, Wrap |
  | Decide | should we build, enter, buy, price | Ask, Why, Who, Inside or outside, List, Choose, Wrap |

- **Show your own hands.** In a hands-on role, lead with what the user built or decided
  themselves, told as my decision → what shipped → the number. Never offer someone else
  doing the work as the example. Nothing that pitches the user away from the role on offer.
- **Money:** say "base". Never volunteer a figure before the band is known. Prepare lines
  for: the band is below, the band overlaps, "what's your number?", "what are you on now?".
- Never invent or round a number. Flag any figure not in `me/facts.md`.
- **Lock** an answer when the user says so. A locked answer is not reworked again.

## Stage 5: locked answers go to the question bank

A lock is the user's yes. The same day: if `questions/` has a file for that question,
write the locked answer as its `## Ideal answer` (keep the old one below as `Earlier
version (<date>)`) and set its status to `Agreed <date>`. An answer for one company only
goes under `### By company`. **No file yet? Leave it on the prep page:** the bank only
gets questions the user was really asked. `log interview` creates the file if it comes up.

## Stage 6: wrap up

Give the cue-card sheet in the conversation, the three questions to ask, the numbers to
remember and what not to say. Remind the user to have the cue card open during the call
and to leave a buffer beforehand: no interviews back to back, a meal at least an hour
before. Rushed or tired reads as long-winded. List what was
written to the bank, numbered, so any can be undone. **Next: `log interview`** after the
call.
