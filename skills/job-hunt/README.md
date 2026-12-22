# Job hunt skills

Six skills (sets of instructions Claude follows when you type a trigger) for running a job
hunt, cut down from the ones I used so someone else can run them. Each folder is one skill,
plus a template for the folder they keep their files in. They are written for Claude Code.

## The set

Six skills. Four make a loop you repeat for every stage of a hiring process; two help
from the side.

| Step | You type | Skill | What you get |
|---|---|---|---|
| 1 | `log role` | `log-role` | Is this job worth it? The company in plain English, a do no harm check, a fit score both ways |
| 2 | `apply role` | `apply-role` | A tailored resume, an optional landing page, two follow-ups booked |
| 3 | `prep interview` | `prep-interview` | A mock interview, a drill, and a cue card to keep open during the call |
| 4 | `log interview` | `log-interview` | The transcript saved, an honest debrief, your questions added to a question bank |
| End | `close role` | `log-role` | The outcome recorded and the lessons kept |
| Side | `interview me` | `interview-me` | Claude interviews you to draw out your stories and facts |
| Side | `recruiter outreach` | `recruiter-outreach` | Three short messages to get on a recruiter's radar |

Steps 3 and 4 repeat for each stage. Each skill ends by telling you which one is next.

**This set is new.** My longer versions got me through a full job hunt. These
short versions have been tested on a made-up role, not yet by many people. Tell me what
breaks.

## Install

You need Claude Code. Use your personal computer and Claude account, not work ones. You don't
need Marty, the thinking partner in the rest of this repo: this folder works alone.

**The easy way.** Open Claude Code and paste this in:

```
Clone github.com/oliverhappy-ops/marty-os and read skills/job-hunt/README.md. Install the six
job hunt skills from that folder, and copy job-search-template to ~/job-search. Leave the rest
of the repo alone. Show me your plan first, tell me if anything would be overwritten, and
explain anything technical in plain English.
```

**By hand:**

1. Get the files and copy the six skills to where Claude Code looks for them. If you already
   have a skill with one of these names, rename yours first, or it will be overwritten.

   ```
   git clone https://github.com/oliverhappy-ops/marty-os.git
   cd marty-os/skills/job-hunt
   mkdir -p ~/.claude/skills
   cp -R log-role apply-role prep-interview log-interview interview-me recruiter-outreach ~/.claude/skills/
   ```

2. Copy the folder the skills keep their files in. Do this once; skip it if you already have a
   `~/job-search` folder.

   ```
   cp -R job-search-template ~/job-search
   ```

**Then, either way:**

1. Start a new Claude Code session in `~/job-search` and type `interview me about my career`,
   with your resume pasted in or saved as `me/resume-master.md`. That fills two files
   everything else depends on:
   - `me/facts.md`, the ledger: what you did, the number behind it, and where that number
     can be checked. Nothing goes on a resume or into an answer without a row here.
   - `me/stories.md`, the story library: your best stories, each told as Situation, Task,
     Action, Result.
2. Fill in `me/priorities.md` yourself: what you want from a job, in order. Every role is
   scored against it.
3. Type `log role` and paste a job advert.

## Where things are kept

Plain Markdown files in `~/job-search/`. Nothing leaves your computer except what Claude
needs to read to answer you, and the web searches `log role` and `prep interview` run.

```
job-search/
  me/facts.md            the ledger
  me/priorities.md       what you want, in order
  me/stories.md          the story library
  me/lessons.md          what past roles taught you
  me/resume-master.md    the resume every tailored one starts from
  pipeline.md            one line per role: stage, next step, due date
  questions/             the question bank, one file per question
  roles/<company>-<role>/  brief.md, resume.md, prep-s1.md, interview-s1.md ...
  outreach/              one file per recruiter
```

## The question bank

Every time you log an interview, each question you were asked goes into `questions/` as
its own file: what you actually said that day, how long you took, and the answer you wish
you had given. A question that comes up three times becomes part of your core set, and
`prep interview` drills the core set before every round. After a few interviews you stop
being surprised.

`job-search-template/questions/_examples/` holds three made-up examples that show the
layout. The skills ignore that folder.

## Rules the skills keep

- **Ask before you record.** If the company says no recording or no AI, stick to notes typed
  after the call.
- **Nothing is sent for you.** You review and send every resume, message and email.
- **No invented numbers.** Every figure comes from `me/facts.md`.
- **The answer comes first, in the conversation.** Files are the record.
- **A plan before anything is written.** You say yes, then it writes.

## Thanks

To [James Gunaca](https://www.linkedin.com/in/jamesgunaca), a great mentor and coach, and to
[Product Sphere](https://productsphere.co), his community for product managers. If you're job hunting, start with
[his site](https://www.jamesgunaca.com) and [his YouTube channel](https://www.youtube.com/@CoachJamesGunaca).

James's interview tools inspired the AI research and AI prep in `prep-interview`, and
Product Sphere's example interview questions started the question bank these skills grew from.

## Licence

CC BY 4.0, the same as the rest of this repo. Use it, change it and share it, with credit to
Ollie Happy.
