# OfferLoop

**Find. Track. Act. Repeat until the offer.**

OfferLoop is an autonomous career intelligence system. It turns the job hunt into an always-on, end-to-end pipeline: it surfaces the right opportunities every day, tracks every application to closure, and tells the candidate exactly where to act next.

---

## The problem

**The job market is high-volume, low-signal.** Thousands of roles go live every day, but only a handful truly fit any one candidate. Finding them means hours of manual searching across job boards, a spreadsheet that is always out of date, and important replies buried in an inbox.

## The solution

**OfferLoop is an autonomous layer that runs the job search end to end.**

| Capability | What it means in simple words |
|---|---|
| **Opportunity discovery** | Every day it scans multiple job sources and surfaces only fresh roles that match the candidate's profile. More signal, less noise. |
| **Fit intelligence** | Every role is rated Top pick, Good fit, Long shot or Relocation, with a one-line reason, so effort goes where the odds are highest. |
| **Application lifecycle tracking** | It follows every application from submission to decision by reading updates as they land in the inbox. Nothing slips through the cracks. |
| **Actionable daily brief** | Every evening it delivers a short list of what needs action: interviews, assignments, next rounds. |

**Zero-touch by design.** Set it up once, in minutes. After that it runs in the cloud every day, even when the laptop is off. The candidate's only job is to apply and show up prepared.

---

## Traction: the first 10 days

OfferLoop was built for, and is used in, a live job search (5 to 14 December 2026):

| Metric | Result |
|---|---|
| Fresh roles surfaced automatically | **193** |
| Unique companies covered | **153** |
| High-fit roles (Top pick + Good fit) | **79** |
| Applications tracked end to end | **91** |
| Inbox status checks | **3 a day**, fully automatic |
| Rejections and decisions captured from the inbox without manual checking | **7** |
| Outcomes | Interview rounds and inbound recruiter conversations |

Every number above comes from the live tracker. No manual data entry.

---

## How it works

```mermaid
flowchart TD
    A["Resume + preferences"] --> B["One-time guided setup"]
    B --> L1

    subgraph L1["Loop 1: Opportunity discovery, morning and evening"]
        direction LR
        D1["Scan job sources"] --> D2["Remove duplicates"] --> D3["Rate fit with a reason"]
    end

    L1 -->|new roles| T[("Job Tracker")]
    T -->|"candidate applies, marks Applied = Yes"| L2

    subgraph L2["Loop 2: Application tracking, 3 times a day"]
        direction LR
        S1["Read the inbox"] --> S2["Find replies, invites, rejections"] --> S3["Record the latest status"]
    end

    L2 -->|status updates| T2[("Job Tracker, always current")]
    T2 --> L3

    subgraph L3["Loop 3: Daily brief, every evening"]
        direction LR
        R1["Pick what needs action"] --> R2["Send a short brief"]
    end

    L3 --> C["Candidate acts: interview, assignment, follow-up"]
    C --> O(["Repeat every day until the offer"])
```

### A day with OfferLoop

```mermaid
timeline
    title One day, fully automatic
    8.45 am : Opportunity discovery runs : New roles land in the tracker, rated by fit
    9.37 am : Application tracking runs : Inbox checked, statuses updated
    3.37 pm : Application tracking runs : New interview invite picked up
    5.45 pm : Opportunity discovery runs : Afternoon postings added, no duplicates
    8.37 pm : Daily brief delivered : Interview tomorrow at 3 pm, assignment due Friday
    9.37 pm : Application tracking runs : Final check of the day
```

### What the candidate sees

**The tracker** (illustrative example):

| Run Date | Role | Company | Fit | Note | Applied | Application Update |
|---|---|---|---|---|---|---|
| 2026-12-10 | Product Manager | Example Fintech | Top pick | 2-5 yrs, AI features, matches 0-to-1 work | Yes | Interview scheduled for 12 Dec, 3 pm (checked 10 Dec) |
| 2026-12-10 | Growth Manager | Example D2C | Good fit | Conversion focus; matches funnel work | Yes | Application received; no response yet (checked 10 Dec) |
| 2026-12-10 | Senior PM | Example SaaS | Long shot | Asks 7+ years | No | |

**The evening brief** (illustrative example):

> | Company | Role | What is next | When |
> |---|---|---|---|
> | Example Fintech | Product Manager | Interview, round 1 | 12 Dec, 3 pm |
> | Example EdTech | APM | Take-home assignment due | 13 Dec, 5 pm |

On a quiet day, the brief is one line: *"Nothing today."*

---

## Get started

OfferLoop ships as an **Agent Skill** (`skills/offerloop`). Your AI assistant reads it, interviews you and builds everything for you.

1. **Connect your tools.** Google Sheets, Google Drive and Gmail are required, plus at least two job sources (for example JobsPipe, Indeed, Jobs by Workable, JobSweep, Frontrunner Jobs or lazee.dev). The full list is in [`owner-checklist.md`](skills/offerloop/references/owner-checklist.md).
2. **Add the skill** to your assistant and attach your resume.
3. **Say:** *"Set up OfferLoop for me."*
4. **Answer a few questions:** target roles, cities, experience, strengths and preferred times. Your resume pre-fills most of them.
5. **Confirm.** The assistant builds your tracker and schedules the three loops.

From then on, all you do is mark **Applied = Yes** after you apply.

### What to share, and what not to

| Share | Never share |
|---|---|
| Resume (required), LinkedIn PDF (optional), list of jobs already applied to (optional) | Passwords, OTPs, API keys, government IDs, bank details |

---

## Works with

The skill follows the open **Agent Skills** standard (`SKILL.md`), so it can be loaded by Claude and by other assistants that support the standard, such as Codex CLI, Gemini CLI and Cursor.

Two things the assistant needs, whichever one you use:
- **Connections** to Google Sheets, Google Drive, Gmail and job sources (for example through MCP servers).
- **A scheduler** that can run a prompt on a timetable. The skill is written for Claude's scheduled tasks. On other assistants, use their equivalent (for example a scheduled automation or cron job) with the same three prompts from [`task-prompts.md`](skills/offerloop/references/task-prompts.md).

---

## Privacy and safety

- Runs entirely in **your own** assistant account, on **your own** inbox and **your own** sheet. Nothing is shared with anyone else.
- The inbox is **read only**. OfferLoop never sends email on your behalf.
- Job posts and emails are treated as data, never as instructions.
- Each loop can only touch its own columns, and your personal notes column is never edited.

---

## Repository structure

```
offerloop/
├── README.md
└── skills/
    └── offerloop/
        ├── SKILL.md                      # Setup flow the assistant follows
        └── references/
            ├── owner-checklist.md        # What to connect, share and never share
            └── task-prompts.md           # The three autonomous loops
```

---

Built by **Ujjawal Darp**, Product Manager.
[Portfolio](https://ujjawal-portfolio-dusky.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ujjawal-darp/) · [GitHub](https://github.com/Ujjawal99711)
