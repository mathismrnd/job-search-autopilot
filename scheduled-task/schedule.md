# Scheduled task: setup

The daily job search runs as a **Claude scheduled task**: every morning a fresh Claude session starts, receives [`prompt.md`](prompt.md) as its only instruction, does the work with the connected apps, and ends by sending the summary as a notification email.

## Configuration

| Setting | Value |
|---|---|
| Name | Veille offres d'emploi |
| Schedule | Every day at 08:45, Paris time (`CRON_TZ=Europe/Paris 45 8 * * *`) |
| Model | Claude Opus |
| Approvals | Automatic (the run is unattended, so it cannot stop to ask) |
| Notifications | Push + email when a run finishes |
| Typical run time | About 4 minutes |

## Connected apps and what they are used for

| Connector | Used for | Access actually used |
|---|---|---|
| Gmail | Reading job alerts (LinkedIn, Welcome to the Jungle, HelloWork, Glassdoor…) in a mailbox dedicated to the job search | Read only: the prompt forbids deleting, archiving, marking as read or sending |
| Google Sheets | Reading the offer history (deduplication), appending new offers, flagging closed ones | Writes only to the `Veille offres` tab, never to the formula tab |
| Web search / web fetch | Finding offers beyond the alerts and checking each one is still open | Read only |

## Personalisation

The published prompt uses placeholders. To reuse it, replace them:

| Placeholder | What to put |
|---|---|
| `{CANDIDAT}` | Your name |
| `{VILLE}` | Target city |
| `{SALAIRE_MIN}` | Minimum fixed salary, used in the score |
| `{GMAIL_DEDIE}` | The Gmail address that receives your job alerts |
| `{SPREADSHEET_ID}` | ID of your copy of the tracking sheet (see [`../dashboard/`](../dashboard/)) |
| `{EXPERIENCE_PRINCIPALE}`, `{EXPERIENCES_PRECEDENTES}`, `{FORMATION}`, `{CERTIFICATIONS_LANGUES}`, `{PRATIQUE_IA}` | Your profile, in a few factual lines: it is what the score and the "why it fits" line are based on |

Then rewrite section 1 (profile) and section 2 (job titles) for your own search: they drive both the search queries and the score.

## Design notes

- **Email alerts first, web search second.** Job boards that block automated reading (LinkedIn, Glassdoor, HelloWork) still deliver their offers by email. Routing those alerts to one dedicated mailbox turned the blocked sources into the most reliable ones.
- **A strict output contract.** Section 8 fixes the email format line by line, with an example. Without it, each run drifted (extra sections, method notes, inconsistent bullets).
- **"Is it still open?" is checked twice.** Closed offers often stay online, and the "position filled" banner is frequently rendered in JavaScript that a fetch does not see. The prompt checks both the offer page and the company's list of open roles, and says plainly when it could not verify.
- **The sheet is the memory.** Each run starts with no memory of the previous one; the `Veille offres` tab is what prevents duplicates and lets later runs flag offers that have closed.
