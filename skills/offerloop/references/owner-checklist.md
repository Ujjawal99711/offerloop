# Owner checklist: what to connect and what to share

Show this to the owner at the very start, before the interview. It tells them what to connect in Claude and what to have ready, so setup runs in one sitting.

---

## A. Connectors to connect in Claude

Connect these from Claude's connector settings before starting. Claude will check which ones are on and suggest any that are missing.

### Required (the system does not work without these)

| Connector | Why it's needed |
|---|---|
| **Google Sheets** | Writes new jobs and application updates into the Job Tracker. |
| **Google Drive** | Creates the Job Tracker sheet. |
| **Gmail** | Reads job emails (interview invites, assignments, rejections) to update application status. Read-only use: the tasks never send email. |

### Job search connectors (connect at least 2; more means better coverage)

| Connector | Best for | Note |
|---|---|---|
| **JobsPipe** | Broad coverage, 60+ sources, strong filters | Uses credits from the connected account; check the balance from time to time. |
| **Indeed** | Large general job board | Free. |
| **Jobs by Workable** | Startup and company career pages on Workable | Free. |
| **JobSweep** | Company career sites (ATS), duplicates merged | Without a key, limited to about 50 requests a day. |
| **Frontrunner Jobs** | Employer career pages | Free to search. |
| **lazee.dev Jobs** | Tech roles from company career pages | Monthly quota on the account. |
| **Jobaaj** | India jobs | India only. |
| **ASAI** | India tech jobs from career pages | India only. |
| **First Monday** | Remote jobs, by country | Remote roles only. |

Not recommended: **ConnectSafely** (LinkedIn job search) needs a paid API plan; the search task skips it if it errors.

### Also needed
- **Scheduled tasks** must be available in the Claude account (Claude checks this). Without them, only the sheet can be set up.
- **Phone push notifications**: install the Claude mobile app and sign in to the same account to get the run summaries on the phone.

---

## B. What to share with Claude

### Documents
| Document | Required? | Used for |
|---|---|---|
| **Resume (PDF)** | Required | Claude reads it to pre-fill experience, strengths and likely target roles, then asks the owner to confirm. |
| **LinkedIn profile (PDF export)** | Optional | Fills gaps the resume doesn't cover. |
| **List of jobs already applied to** | Optional | Company, role, date applied and link, so status tracking starts right away. A screenshot, a pasted list or an existing sheet all work. |

### Data points (Claude asks for these; have them ready)
| Data point | Example | Used by |
|---|---|---|
| Full name | Ujjawal Darp | All tasks |
| Gmail address where job emails arrive | name@gmail.com | Status check, summary |
| Time zone | Asia/Kolkata | All schedules |
| Target job titles (every variant) | Product Manager, APM, Program Manager | Search |
| Target cities, in priority order | Gurugram, Noida, Delhi | Search |
| Open to relocation? Which cities? | Bangalore, Mumbai | Search ("Relocation" group) |
| Work mode | On-site / hybrid / remote / any | Search |
| Total experience and best-fit band | 4 years; roles asking 2-5 years | Search (fit rating) |
| Roles or areas to skip | Internships, sales, director/VP | Search |
| 4-6 strengths | AI products, 0-to-1, growth, SQL | Search (fit rating and notes) |
| Search frequency and time(s) | Twice a day, 8:45 am and 5:45 pm | Schedules |
| Status check frequency and times | 3 times a day | Schedules |
| Evening summary time | 8:37 pm | Schedules |
| Notifications | Phone push; email only if wanted | Schedules |
| New sheet or existing sheet link | New | Sheet setup |

---

## C. What NOT to share

The system never needs these. Don't paste them into the chat:
- Passwords, OTPs or API keys
- Government IDs (PAN, Aadhaar, passport) or bank details
- Salary slips or offer letters

Current and expected salary are not needed for this setup either. They only matter for writing application emails later.
