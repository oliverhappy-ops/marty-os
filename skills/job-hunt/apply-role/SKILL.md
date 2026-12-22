---
name: apply-role
description: "Step 2 of a simple job-search loop: the application itself, once `log role` has given a fit verdict the user has seen. Trigger `apply role` (also \"apply for [company]\", \"resume and landing page for X\"). Builds a tailored two-page resume from the user's master resume and facts ledger, behind a sign-off gate; shows what the master should learn from it; optionally builds a one-page landing page for the role; then marks the role as applied and drafts two follow-ups inside a week. Never sends anything: the user reviews and sends. Next step: `prep interview`."
---

# apply-role

**Model:** best on Opus, high effort. It runs on any model.

> **Setup, for the person installing this**
> 1. Put this folder at `~/.claude/skills/apply-role/` (Claude Code).
> 2. It reads and writes Markdown files in `~/job-search/` (see `log-role` for the folder).
> 3. It needs `me/resume-master.md` (your standing resume, pasted in as text) and
>    `me/facts.md` (the numbers you can stand behind). Run `log role` on the job first.
> 4. Type `apply role` and name the company.

Step 2 of the loop: `log role` → **`apply role`** → `prep interview` → `log interview`,
repeated for each stage, then `close role`.

**Reads:** `roles/<company>-<role>/brief.md`, `me/resume-master.md`, `me/facts.md`,
`me/stories.md`. **Writes:** `resume.md`, `sources.md`, `cover-note.md`, `follow-ups.md`
and (optional) `landing.html` in the role's folder; the role's line in `pipeline.md`.

## Before you start

- A `log role` verdict must exist, **and the user must have seen it and said to go.** If
  there is no brief, run `log role` first, lightly. Never start a resume on the strength of
  a score the user hasn't weighed.
- The order is fixed: resume first, because it decides the landing page's examples.
- What may leave the session: drafts in the role's folder. Nothing is sent to anyone.

## Stage 1: the tailored resume

1. **Requirements map first.** List the recruiter's asks and the advert's must-haves, in
   their words, and map each to one or more lines the resume will carry.
2. **Start from the master**, not a blank page. Rewrite the profile for this reader. Use
   the advert's job title where that is honest.
3. **Every number, date, title and employer has a `confirmed` row in `me/facts.md`.** A
   line with a number and no row comes out, or goes to the user as a question; when they
   confirm it, add the row straight away, with their yes. A line with no number can stay
   if the master has it. Never drop a claim silently: flag it and let them choose.
4. **The master's wording counts as approved and is used word for word.** List anything
   new or reworded under the draft, as `New wording to check`. Rewording may echo the
   advert's vocabulary; it never adds a fact.
5. **Layout: two pages, outcomes first.**
   - **Page 1:** contact line, personal statement, then the two latest roles.
   - **Page 2:** earlier roles, going back 10 to 12 years, then a few bullets on interests,
     then education. Then stop. With a shorter career, one page is fine.
   - **Each role** opens with one sentence: the company, the role and the biggest outcome.
     Then three to five bullets, each with the outcome first and then what the user did. The
     oldest role may have two.
   - **Percentages over exact numbers where possible:** from this, to that, in this long.
     Work a percentage out only from figures in `me/facts.md`, and show the sum in
     `sources.md`. If the ledger has only the exact number, use that or ask.
   - **Show scale and range:** team size, and the variety of roles, where the ledger has them.
   - No skills table: work those words into the bullets. Plain language, no em-dashes.
6. **Hand over a source sheet** (`sources.md`) with the draft: every line, and the ledger
   row behind it. Re-check every line, even ones an earlier draft called confirmed.
7. **Sign-off gate.** `resume.md` stays a draft until the user has read it, edited it and
   talked it through. Nothing is exported or sent before that. This skill doesn't make
   the PDF: the user pastes the signed-off text into their own template and exports it.
8. **After their edits,** check each change against the ledger like any other line (a new
   claim needs a row), then note what to learn: wording they prefer, lines they cut.

**Application forms:** fill from the signed-off resume. Availability is "from <date>,
flexible", never "immediately". Leave salary blank or "open to discussion". The user signs
in and submits.

## Stage 2: what the master should learn

Compare the tailored resume with `me/resume-master.md`, line by line. Class each
difference:

- **Correction:** the master has something the ledger now says is wrong. Always fix.
- **Upgrade:** a tailored line that is sharper or better sourced and useful beyond this
  job. Promote it.
- **Tailoring:** emphasis for this role only. Leave the master alone; note it for the next
  similar role.
- **Unsourced:** a number in the master that the ledger is silent on. Ask; add a row or
  cut it.

Show a short table (master line, tailored line, class, recommendation). One or two
changes: give the replacement text. Three or more: offer to refresh the master, keeping
the old one as `me/resume-master-<date>.md`. Never overwrite the master without a clear yes.

## Stage 3: the landing page (optional)

A one-page pitch for this role, which turns a warm introduction into a meeting. Build it
only once the recruiter has put the user forward or agreed to receive one, not before the
first screen. If the user has nowhere to host a page, skip it, or build the file if they
ask and say it still needs a home.

- **Copy is the only variable; the structure is fixed:**
  1. A greeting to one named person ("Hello <first name>, I'm <name>").
  2. The company's mission, quoted from its own site or the advert. Never write one for
     them.
  3. "My understanding:" about 40 words on what the role needs. Longer is too long on a
     phone.
  4. **Three relevant examples:** three numbers from the resume, chosen for this role, each
     with one line of what it was.
  5. **Why me:** the recruiter's asks as rows, against what the user has done. Short reads
     as senior. An ask with no evidence is left off.
  6. Contact: the email in `me/facts.md` (ask if it isn't there) and the resume.
- No timelines, no promises, no pay.
- Every claim on the page is in `me/facts.md`. Never fix a number on the page; fix the
  ledger first.
- Show the copy in the conversation and agree it before building. Then write
  `landing.html`: one self-contained file, readable on a phone, with
  `<meta name="robots" content="noindex">` so search engines leave it alone.
- The user hosts it and shares the link. Never publish it for them without a clear yes.

## Stage 4: send, mark as applied, follow up

1. **The user sends.** Give them the resume, the page link if there is one, and a short
   covering note in their voice (`cover-note.md`, also shown as plain text).
2. **When they say it's sent,** update the role's line in `pipeline.md`: stage `Applied`
   (leave it if it is already further on), the date, next step "Follow-up 1", due on
   day 3. Day 0 is the day it was sent; a weekend date moves to the nearest weekday.
3. **Follow up twice, inside a week, then move on.** Follow-up 1 on day 3, follow-up 2 on
   day 6. Each is one or two lines and ends with a question. Draft both now into
   `follow-ups.md` with their dates. A reply ends the sequence. After follow-up 2 with no
   reply, set the next step to "No reply: move on" and clear the due date.

## Stage 5: write back what was learnt

Every application turns up material. Before closing, list what should go back into the
user's files, grouped by file, and write it when they say yes:

- New or reworded bullets they approved → the master (Stage 2).
- New facts or figures **the user supplied or confirmed** → `me/facts.md`, with the date
  and where it comes from. Nothing inferred.
- Corrections → the ledger first, then the master.
- Stories that surfaced → `me/stories.md`.

## Before handing over

Every resume number has a source row, and every percentage has its sum. Nothing the ledger
doesn't support is on the resume or the page. Two pages at most, split as in Stage 1. Every
role opens with its one sentence, then three to five outcome-first bullets. The gate was respected: nothing
exported or sent before sign-off. The reply ends with **Next: `prep interview`**.
