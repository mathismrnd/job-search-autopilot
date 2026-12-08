# Tracking dashboard (Google Sheets template)

One Google Sheet holds the whole job search. The scheduled task writes to it every morning; I update the application tab by hand (or with Claude) as processes move forward.

The CSV files in this folder rebuild the sheet with demo data:

| Tab | Demo file | Who writes | Demo data |
|---|---|---|---|
| `Tableau de bord` | (formulas below) | Nobody: formulas only | — |
| `Suivi candidatures` | [`suivi-candidatures-demo.csv`](suivi-candidatures-demo.csv) | Me, with Claude | **Fictional** companies and statuses |
| `Veille offres` | [`veille-offres-demo.csv`](veille-offres-demo.csv) | The scheduled task | **Fictional** offers, in the exact format the task writes |
| `Contacts` | [`contacts-demo.csv`](contacts-demo.csv) | Me | **Fictional** |

## Setup

> Two columns of `Suivi candidatures` and one KPI reflect my own search: `Critère IA` (does the role have an AI component?), `Cible CoS` (is it a Chief of Staff type role?) and the "Chief of Staff / Founder's Associate roles" count. Rename them to the two yes/no criteria that matter for your search; the formulas keep working.


1. Create a Google Sheet with the four tabs above, in that order.
2. In *File › Settings*, set the locale to **France** (formulas use `;` as separator).
3. Import each CSV into its tab (*File › Import › Replace current sheet*).
4. Freeze row 1 in the data tabs, then add the formulas and formatting below.
5. Copy the sheet ID from its URL into the task prompt (`{SPREADSHEET_ID}`).

## Tab `Veille offres` (offer feed)

Columns A to K: `Date envoi | Intitulé | Entreprise | Note /10 | Lieu | Salaire | Date publication | Source | Lien | Statut | Disponibilité vérifiée`

- One row per offer ever sent in the morning email: this is the task's memory (no duplicates, closed offers re-checked for 30 days).
- `Lien` is written as `=HYPERLINK("url";"url")` so it stays clickable.
- `Statut` values: `À traiter` · `À vérifier` · `Postulé` · `Pas intéressé` · `Pourvue (fermée)`. The task only writes the first two and `Pourvue (fermée)`; it never touches a row I have marked `Postulé` or `Pas intéressé`.

Conditional formatting on `Statut`: blue for *À traiter*, amber for *À vérifier*, green for *Postulé*, grey for *Pas intéressé*, red for *Pourvue (fermée)*; closed and rejected rows are greyed out with `=OU($J2="Pourvue (fermée)";$J2="Pas intéressé")`; zebra rows with `=EST.PAIR(LIGNE())`.

## Tab `Suivi candidatures` (applications)

29 columns, from spotting the offer to the last interview step: identity of the offer (company, title, sector, contract, location, salary, source), Claude's assessment (verdict, fit score, AI angle, Chief of Staff target, summary), the application itself (applied?, date, status, interview passed?, current step, people met, next action, due date, priority) and links (offer, Drive folder with the application documents, local folder).

`Statut` values: `À évaluer` · `En réflexion` · `Dossier prêt` · `Candidature envoyée` · `Entretien en cours` · `Offre reçue` · `Refusé` · `Abandonné`.

Conditional formatting: one colour per status, `Priorité` in red / amber / grey, `Échéance` highlighted in red when it is in the past (`date before today`), refused and abandoned rows greyed out.

## Tab `Tableau de bord` (KPIs)

All cells are formulas; nothing is typed by hand.

**Applications (column A/B)**

| Indicator | Formula |
|---|---|
| Offers and leads tracked | `=COUNTA('Suivi candidatures'!C2:C)` |
| Applications sent | `=COUNTIF('Suivi candidatures'!Q2:Q;"Oui")` |
| Sending to confirm | `=COUNTIF('Suivi candidatures'!Q2:Q;"À confirmer")` |
| Interview processes running | `=COUNTIF('Suivi candidatures'!S2:S;"Entretien en cours")` |
| Offers received | `=COUNTIF('Suivi candidatures'!S2:S;"Offre reçue")` |
| Rejections | `=COUNTIF('Suivi candidatures'!S2:S;"Refusé")` |
| Interview rate | `=IFERROR(COUNTIF('Suivi candidatures'!T2:T;"Oui")/B6;0)` |
| Chief of Staff / Founder's Associate roles | `=COUNTIF('Suivi candidatures'!O2:O;"Oui")` |
| Roles with an AI component | `=COUNTIF('Suivi candidatures'!N2:N;"Oui")` |
| High priority still active | `=COUNTIFS('Suivi candidatures'!Y2:Y;"Haute";'Suivi candidatures'!S2:S;"<>Refusé";'Suivi candidatures'!S2:S;"<>Abandonné")` |
| Overdue next actions | `=COUNTIFS('Suivi candidatures'!X2:X;"<"&TODAY())` |

**Pipeline by status (column D/E)**: one `=COUNTIF('Suivi candidatures'!$S$2:$S;D5)` per status, plus a total.

**Daily offer feed (column G/H)**

| Indicator | Formula |
|---|---|
| Offers surfaced by the feed | `=COUNTA('Veille offres'!C2:C)` |
| Offers to process | `=COUNTIF('Veille offres'!J2:J;"À traiter")` |
| Offers scored 8/10 or more | `=COUNTIF('Veille offres'!D2:D;">=8")` |
| Offers filled or closed | `=COUNTIF('Veille offres'!J2:J;"Pourvue (fermée)")` |
| Last feed sent | `=IFERROR(INDEX('Veille offres'!A2:A;COUNTA('Veille offres'!A2:A));"")` |

**Two live lists** built with `FILTER`:

- Offers where I passed at least one interview: `=IFERROR(FILTER('Suivi candidatures'!C2:C;'Suivi candidatures'!T2:T="Oui");"Aucune")` (same pattern for title, status and step reached).
- High priority to handle: `=IFERROR(FILTER('Suivi candidatures'!C2:C;'Suivi candidatures'!Y2:Y="Haute";'Suivi candidatures'!S2:S<>"Refusé";'Suivi candidatures'!S2:S<>"Abandonné");"Aucune")` (same pattern for title, status and next action).

## Tab `Contacts`

`Entreprise | Nom | Rôle | Type d'échange | Date | Canal | Notes / suite`: every recruiter, founder or referral I speak with, so I can prepare follow-ups and interviews.
