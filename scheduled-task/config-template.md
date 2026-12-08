# Configuration template

Fill in each variable, then paste the values into [`prompt.md`](prompt.md) in place of the matching `{VARIABLE}` (or simply give this file and the prompt to Claude and ask it to merge them). The prompt is written in French and targets the French job market; the email it produces is in French.

| Variable | What to put | Tip |
|---|---|---|
| `{CANDIDAT}` | Your first name | |
| `{PROFIL}` | 5 to 10 factual lines: current/last role, past roles, key achievements with their keywords, tools, education, languages | This drives the score and the "why it fits" line. Facts only: the task never invents. |
| `{INTITULES}` | The job titles you are looking for, with their synonyms in French and English | Be generous with synonyms, and add "only keep X if…" rules for ambiguous titles. |
| `{EXCLUSIONS}` | What must never show up | e.g. internships, staffing firms, a sector you don't want |
| `{CONTRATS}` | Accepted contracts | e.g. `CDI uniquement`, `CDI ou freelance` |
| `{VILLE}` | Target city | |
| `{ZONE}` | How far around the city | e.g. `petite couronne acceptable`, `télétravail complet accepté partout en France` |
| `{MODE_TRAVAIL}` | Accepted work modes | e.g. `hybride ou présentiel` |
| `{SALAIRE_MIN}` | Minimum fixed salary | Used in the score: 1 point if met, 0.5 if not shown |
| `{SECTEURS_BONUS}` | Sectors or themes that earn a bonus point | |
| `{BOARDS_METIER}` | Job boards specific to your field | e.g. a niche board for your profession; leave empty if none |
| `{GMAIL_DEDIE}` | The Gmail address that receives your job alerts | A dedicated mailbox keeps the task focused |
| `{SPREADSHEET_ID}` | The ID in the URL of your copy of the tracking sheet | See [`../dashboard/`](../dashboard/) |

Then create the job alerts on the boards that matter to you (LinkedIn, Welcome to the Jungle, Indeed…) with your titles, and have them sent to `{GMAIL_DEDIE}`.

A filled-in example: [`config-example-chief-of-staff.md`](config-example-chief-of-staff.md).
