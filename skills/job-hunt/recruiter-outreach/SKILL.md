---
name: recruiter-outreach
description: "Gets the user on a recruiter's or talent partner's radar when there is no live role. Trigger `recruiter outreach` with the person's name and a screenshot or paste of their profile and a recent post (also \"outreach to [name]\", \"get me on [name]'s radar\"). In a couple of minutes it finds a personal hook, writes a short first message and two follow-ups (day 3 and day 6, then move on), and logs the person with dates so nothing is forgotten. Optionally writes a short personal page to link to. Never sends anything. For a live role with an advert or a brief, use `log role` then `apply role` instead."
---

# recruiter-outreach

**Model:** Sonnet, medium effort, is enough.

> **Setup, for the person installing this**
> 1. Put this folder at `~/.claude/skills/recruiter-outreach/` (Claude Code).
> 2. It reads `~/job-search/me/priorities.md` for the one line that says what you are
>    after, and writes one file per person in `~/job-search/outreach/`. No folder yet?
>    Copy `job-search-template` from the job-hunt folder to `~/job-search`, or let the skill make it.
> 3. Type `recruiter outreach`, give the name, and paste or screenshot their profile and
>    a recent post.

Outside the main loop (`log role` → `apply role` → `prep interview` → `log interview`).
The aim is a couple of minutes per person: one recruiter in, three ready-to-paste
messages out.

## When to use which skill

| Situation | Skill |
|---|---|
| A recruiter or talent person, no specific role, "get me on their radar" | `recruiter-outreach` |
| A live role, an advert or a recruiter's brief | `log role`, then `apply role` |

## The rule: follow up twice, inside a week

Every outreach gets message 1, follow-up 1 on day 3 and follow-up 2 on day 6. Then stop
and move on. Day 0 is the day message 1 is sent. A date that lands on a weekend moves to
the nearest weekday. Cold or warm, the rhythm is the same; only the wording changes. Three short
messages a few days apart get more replies than one long one, and stopping after the
third keeps it polite.

## Inputs

The folder is `./job-search/` if the current folder has one, otherwise `~/job-search/`.
If neither exists, offer to create it with `me/priorities.md`, `pipeline.md` and
`outreach/` (the full layout is in `log-role`).

The user gives the person's **name** and a **screenshot or paste** of their profile and a
recent post. Read from them:

- Firm and title, from the profile, not from what the user remembers. Say so if they
  differ.
- Connection level. If a connection request is already pending, a connect note can't be
  used.
- **A hook:** a promotion, a new role, a post they wrote, a placement they announced.
- Two people can share a first name; always use the surname in the file name.

Ask once, in one go, for whatever the paste doesn't show: the link to their profile,
whether the user knows them, whether a connection request is already out, and whether the
user has a site or page to link to.

No research, no fit score, no resume tailoring. If a step needs more than a minute, skip
it and say so.

## Stage 1: the ask

Read `me/priorities.md` for the standing ask: the level, the field, and how the user
wants to work, in one line ("a [level] role in [field], hybrid, [n] days a week in
[city]"). If it isn't there, ask once and offer to save it in `me/priorities.md` under
"What I'm after, in one line".

- Be specific. A recruiter can only match what they can picture.
- Never put pay in a first message or on a page.
- Any fact about the user in a message (a result, a number, an employer) must be in
  `me/facts.md`. If that file is empty, keep the message to the hook and the ask.
- **The hook is about them, not the user.** If their post speaks to hiring clients, not
  candidates, congratulate them on the news in it, or pick up the field they place in.

## Stage 2: the messages

Plain text blocks, ready to paste. Every message is short and **ends with a question**.

1. **Message 1 (now).** "Hi <First>," then the opening line: "I'd love to be on your
   radar." (or "back on your radar" for someone who knows the user). Then the personal line (the hook), one line on
   what the user is after, a link if there is one, and a clear ask as a question: "Would
   you be up for a 15-minute chat next week about the briefs you're seeing?" If another
   channel has already been used, mention it, so this reads as one note, not a chase.
2. **Follow-up 1 (day 3).** One or two lines: floating it back up, the same ask.
3. **Follow-up 2 (day 6), the off-ramp.** Lets them off the hook and leaves a smaller
   question: "If a [level] brief lands, I'd love a shout. Is anyone else on your desk
   worth a chat in the meantime?"

**Warm contacts** (they know the user): the same rhythm with gentler wording. Follow-up 1
is one light line ("no rush at all"); follow-up 2 is the off-ramp.

**Channels.** On LinkedIn, someone already connected gets message 1 as a message. Someone
not yet connected can't be messaged until they accept, so the connection request carries
message 1 as its note, cut to 200 characters or fewer: the opening line, the ask, the
question. Write that short version too. If a request is already pending, no note can be
added: wait for the accept, or use email if there is one. The clock for the follow-ups
starts the day message 1, or the note, goes out.

**Booking link:** never in message 1; it reads as presumptuous to a recruiter. Use it only
in a reply once they have said yes.

## Stage 3: a personal page (optional)

If the user has a site, a short page addressed to this person makes message 1 land: a
greeting by first name, one line ("I'd love to be on your radar"), a paragraph of 35 to 40
words (the hook first, then the ask), then the user's key results and resume. Keep it
unlisted (`noindex`). Show the copy first; build only on a yes; the user publishes it.
With no site, skip this and link the resume or a profile instead.

## Stage 4: log it

Write `outreach/<first>-<last>.md` so the user can act from the file alone:

- The person: name, firm, title, profile link, email if known, the hook.
- The schedule with real dates: message 1 (today), follow-up 1 (day 3), follow-up 2
  (day 6).
- All three messages.
- A status line: `Drafted <date>` to start with, then `Sent message 1 on <date>` and so
  on. When the user reports back, update this line and the pipeline line, and re-date the
  follow-ups from the day message 1 really went.

This file is written straight away, without a separate yes: it holds drafts only.

Add a row to `pipeline.md`, using its columns: role `Outreach: <First Last>, <Firm>`,
stage `Outreach`, next step (which message is next), due (its date), applied (the date
message 1 was sent), notes. Check for an existing file for the person first, and update it
rather than make a second.

A reply ends the sequence. After follow-up 2 with no reply, set the line to "No reply:
move on" with no due date.

## Stage 5: hand over

Links first (the profile, the file, the page if there is one), then the three messages in
plain text blocks, then the dates. The user sends; this skill never does.
