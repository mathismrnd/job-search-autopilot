# Example configuration: a Chief of Staff search in Paris

This is the search the task was built for (the profile is shortened and kept generic).

**`{PROFIL}`**
```
4 ans de bras droit des fondateurs d'une fintech de crédit : dossier d'agrément auprès du régulateur, structuration de financements, reporting KPI pour la direction, CRM et automatisations (API, no-code), modèle de scoring, acquisition payante, management d'une petite équipe.
Avant : juriste / DPO en banque.
Formation : MBA en management, master en droit des affaires. Anglais courant.
Pratique concrète de l'IA : automatisation, LLM pour la relation client et l'analyse de dossiers.
```

**`{INTITULES}`**
```
Chief of Staff (to CEO, COO, CTO, CAIO…), Head of Staff, Founder's Associate / Founders Associate / Founder Associate, CEO Office Associate, Bras droit (du fondateur, du CEO, du dirigeant), Right Hand (to the founder, to the CEO), Executive Assistant (to the CEO/founder ; ne garder que les postes à dimension stratégique, pas le secrétariat pur), Business Manager to the CEO, Chargé(e) de mission auprès du CEO / de la direction générale, Chef de cabinet / Directeur de cabinet (entreprise), Strategic Projects Manager / Chargé(e) de projets stratégiques, Special Projects Lead, Associate (seulement Strategy Associate, Strategy & Operations Associate, Business Operations Associate, BizOps, Operations Associate, Founding Associate).
```

| Variable | Value |
|---|---|
| `{EXCLUSIONS}` | Associates d'avocats, de M&A junior et de cabinets de conseil ; conseil en cabinet et ESN avec staffing chez le client ; stages et alternances ; freelance |
| `{CONTRATS}` | CDI salarié |
| `{VILLE}` | Paris |
| `{ZONE}` | petite couronne acceptable |
| `{MODE_TRAVAIL}` | hybride ou présentiel |
| `{SALAIRE_MIN}` | (not published) |
| `{SECTEURS_BONUS}` | fintech, banque, assurance, crédit, legaltech/regtech, IA, startups en croissance ; volet IA dans le poste |
| `{BOARDS_METIER}` | chiefofstaffjob.com |

## Other searches, same task

Only the variables change. For instance:

- **Data analyst in Lyon**: `{INTITULES}` = Data Analyst, Business Analyst, Analyste de données, BI Analyst, Analytics Engineer (seulement si SQL/BI) ; `{BOARDS_METIER}` = job boards data ; `{EXCLUSIONS}` = stages, postes 100 % Data Engineering.
- **Product manager, full remote**: `{ZONE}` = télétravail complet accepté partout en France ; `{MODE_TRAVAIL}` = full remote ou hybride 1 jour/semaine.
