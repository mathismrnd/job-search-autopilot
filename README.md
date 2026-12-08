# Job Search Autopilot: a daily job feed and an application kit, run by Claude

![Status](https://img.shields.io/badge/status-in%20daily%20use-brightgreen) ![Stack](https://img.shields.io/badge/stack-Claude%20%7C%20Gmail%20%7C%20Google%20Sheets-blue) ![Runs](https://img.shields.io/badge/runs-every%20morning%2C%208%3A45-blueviolet) ![Cost](https://img.shields.io/badge/extra%20cost-%E2%82%AC0-success) ![Demo data](https://img.shields.io/badge/tracking%20data-fictional-lightgrey)

## At a glance

| | |
|---|---|
| **Problem** | Chief of Staff roles are posted under a dozen different titles, across a dozen job boards, and many stay online after they are filled. Checking everything by hand every day took time I wanted to spend on applications. |
| **Solution** | A Claude scheduled task that reads my job alerts, searches the boards, checks every offer is still open, scores it out of 10 against my profile and emails me a short list each morning, while logging everything in a Google Sheet. A Claude skill then turns any offer into a full application pack: tailored CV, cover letter, cover email and interview prep. |
| **Outcome** | About 90 offers surfaced, scored and checked in the first 4 weeks; 14 later detected as closed and flagged automatically. Each morning: a 2-minute email to read instead of an hour of searching. |
| **My role** | Solo: process design, prompt and skill writing, sheet design, iteration on real runs. |
| **Build time** | First run in an afternoon, then refined over several weeks of daily use. |

## How it works

```mermaid
flowchart LR
    A[Job alerts<br/>LinkedIn, WTTJ, HelloWork, Glassdoor] -->|forwarded| B[Dedicated Gmail]
    B --> C[Claude scheduled task<br/>every day at 8:45]
    W[Web search<br/>job boards, ATS, career pages] --> C
    C -->|dedupe, check still open,<br/>score /10| D[(Google Sheet<br/>tracking dashboard)]
    C -->|5-line summary per offer| E[Morning email]
    E -->|offer worth it| F[Claude skill<br/>application pack]
    F --> G[Tailored CV · cover letter ·<br/>email · interview prep]
    G --> D
```

## What's in this repository

| Folder | Content |
|---|---|
| [`scheduled-task/`](scheduled-task/) | The full prompt of the daily task ([`prompt.md`](scheduled-task/prompt.md), in French) and its configuration and design notes ([`schedule.md`](scheduled-task/schedule.md)) |
| [`sample-output/`](sample-output/) | An example of the morning email |
| [`dashboard/`](dashboard/) | The Google Sheets tracking template: tab structure, statuses, KPI formulas and demo CSVs |
| [`skill/candidature-finance-fr/`](skill/candidature-finance-fr/) | The Claude skill that builds an application pack (in French, for the French market) |

## Part 1: the daily job feed

**Key features:**

- **Two sources, one list**: job alerts arriving by email are read first (they cover the boards that block automated reading), then at least 12 targeted web searches cover the rest: Welcome to the Jungle, Indeed, Apec, Station F, VC job boards, and ATS pages (Lever, Greenhouse, Ashby, Teamtailor).
- **A broad title net**: Chief of Staff, Founder's Associate, CEO Office, *bras droit*, *chargé de mission auprès du DG*, strategic projects, BizOps… with explicit exclusions (law-firm or consulting associates, internships, staffing firms).
- **"Is it still open?" checked twice**: the offer page and the company's list of open roles. When a page can't be read, the email says so rather than guessing.
- **A score out of 10** on six weighted criteria: scope, fit with my experience, salary, location and contract, AI or target sector, feasibility.
- **Self-maintaining history**: every offer is logged in the sheet, never sent twice, and re-checked for 30 days; offers that close are marked and listed at the bottom of the next email.
- **Strict output format**: five lines per offer (link, availability, why it fits, watch-out), readable in ten seconds on a phone. See the [example](sample-output/daily-email-example.txt).

**Key trade-offs:**

- **A prompt over a scraper**: job boards change their pages and block bots; a model that reads alerts, searches and cross-checks adapts without code maintenance.
- **Email alerts as the backbone**: the boards that block automated reading still send their offers by email, so forwarding them to a dedicated inbox made those sources the most reliable.
- **Honesty over volume**: an offer that can't be verified goes to an "à vérifier toi-même" section instead of the main list, and nothing (salary, date, link) is ever filled in by guesswork.
- **Read-only where it matters**: the task never deletes, archives or sends from the mailbox, and never writes to the KPI tab.

## Part 2: the application pack (Claude skill)

When an offer is worth it, I share the link with Claude and the skill [`candidature-finance-fr`](skill/candidature-finance-fr/SKILL.md) produces four deliverables in a dated folder:

1. **A tailored one-page CV**: same facts, reordered and reworded around the offer's missions, with its keywords integrated naturally so the CV gets through applicant tracking systems (ATS) without keyword stuffing.
2. **A cover letter in French** (or a cover paragraph): focused on what the CV doesn't say: why this company, why now, how I see the role.
3. **A cover email**, 5 to 7 lines, ready to paste.
4. **Interview prep** of 3 to 5 pages: company and role analysis, the questions likely to come up for my profile, STAR answers built on my real experience, and questions to ask.

The skill's [reference files](skill/candidature-finance-fr/references/) encode what I validated over many applications: the CV structure and wording rules, French letter conventions, the email template, the interview-prep outline, and French finance vocabulary (ACPR, AMF, LCB-FT, FCT…). Its golden rules: never invent a fact or a number, no keyword stuffing, no sentence copied from the CV into the letter.

## Results

| Metric | Result |
|---|---|
| Offers surfaced, scored and availability-checked | About 90 in the first 4 weeks |
| Closed offers detected after being sent | 14, flagged automatically |
| Daily run time | About 4 minutes, unattended |
| My time each morning | About 2 minutes to read the email |
| Time to produce a full application pack | A few minutes, then my own review |
| Applications sent with the skill | About 50 |
| Interviews obtained | About 10, i.e. 1 application in 5 |
| Extra cost | €0 on top of my Claude subscription |

**Key takeaway:** the hard part was not finding offers, it was trusting the list. Most of the iterations went into verification rules (closed offers that stay online, pages rendered in JavaScript, aggregators showing stale offers) and into a fixed output format. That is what turned a noisy search into an email I actually act on.

## What this project shows

- **Turning a daily chore into a system**: from manual searching on a dozen sites to a scheduled, unattended process with a human only for the decision to apply.
- **Designing reliable AI workflows**: explicit rules, verification steps, a strict output contract, and an honest "not verified" state instead of hallucinated certainty.
- **Building on tools a team already uses**: Gmail, Google Sheets and Claude, no server and no code to maintain.
- **Thinking like an operator**: a dashboard built around decisions (what to process today, what is overdue, where I stand in each process).

> All data in this repository is fictional: company names, links and statuses in the email example and the demo sheets are made up. The prompt and the skill are the real ones, with my profile and personal settings replaced by placeholders.
