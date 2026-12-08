---
name: "job-application-pack"
description: "Pilote la création d'un dossier de candidature complet pour une offre d'emploi en France, quel que soit le métier : CV personnalisé et optimisé pour les ATS, lettre de motivation (ou paragraphe de cover letter), email d'envoi prêt à copier, et prépa entretien approfondie (3-5 pages). Use this skill whenever the user mentions postuler, candidature, offre d'emploi, lettre de motivation, prépare-moi à un entretien, écris-moi une LM, ou partage une fiche de poste, un lien LinkedIn / Welcome to the Jungle / Apec / cadremploi / une annonce de recrutement, even if they don't explicitly say crée un dossier. Trigger même si l'utilisateur ne demande qu'un seul livrable (par exemple juste la lettre). Trigger aussi pour des demandes de tailoring CV ou de prépa entretien isolée. Ne pas trigger pour la rédaction d'offres d'emploi côté recruteur ni pour le sourcing de candidats."
---

# Skill : dossier de candidature (marché français)

Ce skill produit un **dossier de candidature complet** pour le candidat, adapté au marché français et à n'importe quel métier.

Le métier et le secteur se règlent par deux éléments : le CV de référence du candidat (ses faits) et, s'il existe, un **fichier de contexte secteur** dans `references/secteurs/` (vocabulaire, régulateurs, certifications, codes du secteur). Le dépôt fournit `references/secteurs/finance-fr.md` comme exemple ; pour un autre secteur, créer un fichier sur le même modèle (ou demander à Claude de le rédiger), puis l'indiquer dans la bio du candidat.

## Setup — fichiers de référence du candidat

Avant tout, lire les fichiers de référence du candidat dans son workspace :

- **CV de référence** : `<DOSSIER_CARRIERE>/cv-reference.docx` (utiliser le skill `docx` pour le lire)
- **Bio / pitch perso** : `<DOSSIER_CARRIERE>/bio.md` (lecture directe)

Si l'un des deux fichiers n'existe pas :
1. Demander à l'utilisateur de le placer dans le dossier `<DOSSIER_CARRIERE>/`, OU
2. Lui proposer de coller le contenu dans le chat / d'attacher le fichier à la conversation
3. Ne jamais inventer d'expériences, certifications ou diplômes absents du CV de référence

## Workflow — toujours en 6 étapes

### 1. Récupérer l'offre

L'offre peut arriver sous 3 formes :
- **Texte collé** dans le chat → l'utiliser directement
- **URL** (LinkedIn, Welcome to the Jungle, Apec, site corporate, etc.) → utiliser `WebFetch` pour récupérer le contenu
- **Fichier joint** (PDF, image, docx) → utiliser le skill approprié pour extraire le texte

Si l'offre est trop courte (< 100 mots) ou pas de description claire du poste : demander à l'utilisateur de fournir plus de contexte avant de générer quoi que ce soit. Une candidature bâclée vaut moins que pas de candidature.

### 2. Analyser l'offre — checklist mentale

Extraire et noter (à part, pas dans les livrables finaux) :

- **Entreprise** : nom, secteur, taille, positionnement, actu récente si trouvable
- **Poste** : intitulé exact, niveau (junior / confirmé / senior / direction), rattachement hiérarchique
- **Missions** : top 5-7 missions citées dans l'offre, dans l'ordre où elles apparaissent (souvent = ordre d'importance)
- **Compétences techniques** must-have vs nice-to-have (séparer)
- **Compétences comportementales** explicitement mentionnées
- **Mots-clés à intégrer** : termes spécifiques au métier (ex : "modélisation Bâle III", "PCAF", "Solvency II", "AMF/ACPR", "FCT", "structuration", "KYC/LCB-FT", "MiFID", "CIR", "due diligence")
- **Ton de l'offre** : très corporate, startup, mission-driven, technique pur ?
- **Indices culturels** : mentions de valeurs, méthodologies, outils (Bloomberg, Reuters, Power BI, SQL, Python…)

### 3. Faire le match analyse (interne, ne pas livrer)

Pour soi-même avant d'écrire :

- **3 forces majeures** du candidat qui résonnent avec l'offre → ce sont les éléments à mettre en haut du CV et à exploiter dans la lettre
- **2-3 gaps potentiels** → soit les compenser par des expériences proches, soit ne pas en parler et laisser le recruteur poser la question, soit les transformer en atout (regard externe, capacité d'apprentissage)
- **Angle d'accroche** pour la lettre : qu'est-ce qui crée du sens entre cette offre précise et le parcours du candidat ?

### 4. Générer les livrables

**Tous les livrables vont dans** : `<DOSSIER_CARRIERE>/candidatures/<YYYY-MM-DD>-<entreprise-slug>-<poste-slug>/`

Slug = kebab-case, sans accents, max 30 caractères chacun. Exemple : `2026-05-04-bnp-paribas-risk-manager-credit/`

Les 4 livrables, dans cet ordre :

| # | Fichier | Format | Cf. référence |
|---|---|---|---|
| 1 | `01-CV-<Nom>-<entreprise>.docx` | Word | `references/cv-tailoring.md` |
| 2 | `02-Lettre-motivation-<entreprise>.docx` | Word | `references/lettre-motivation-fr.md` |
| 3 | `03-Email-candidature.md` | Markdown | `references/email-candidature.md` |
| 4 | `04-Prepa-entretien-<entreprise>.docx` | Word | `references/prepa-entretien.md` |

Lire le fichier de référence correspondant **avant** d'écrire chaque livrable. Les références contiennent la structure exacte, les conventions FR, les pièges à éviter et des exemples de formulations.

Pour la création des `.docx`, utiliser le skill `docx`.

### 5. Si l'utilisateur demande un livrable partiel

Si l'utilisateur dit explicitement "juste la lettre", "uniquement la prépa entretien", "fais-moi seulement le CV" → ne produire que ce livrable, mais conserver l'analyse complète de l'offre. À la fin, proposer de générer les autres livrables (offre proactive courte, pas insistante).

### 6. Présentation finale

Après création :
- Utiliser `present_files` (ou des liens `computer://`) pour exposer chaque fichier individuellement
- **Synthèse en 4-5 lignes max** : entreprise, poste, angle d'accroche choisi pour la lettre, 1-2 points de vigilance pour l'entretien
- Ne **pas** redonner tout le contenu des livrables — l'utilisateur peut les ouvrir

## Garde-fous (règles d'or)

1. **Pas d'invention.** Le CV ne doit rien contenir qui ne figure pas (au moins implicitement) dans le CV de référence ou la bio. Pas de chiffres inventés, pas de certifs fantômes, pas d'employeurs imaginaires.
2. **Pas de keyword stuffing.** Les mots-clés de l'offre s'intègrent naturellement, ils ne se collent pas en bloc en bas du CV.
3. **Une lettre, pas un copier-coller du CV.** Le CV portant déjà des réalisations qualifiées et chiffrées, la lettre se concentre sur ce qu'il ne dit pas : pourquoi CETTE entreprise, pourquoi maintenant, et une projection plus détaillée dans le poste. Aucune phrase du CV reprise mot pour mot.
4. **Sobriété, mais CV incarné.** Pas d'enthousiasme excessif, pas d'emojis, pas de formules creuses ("dynamique et motivé", "polyvalent", "force de proposition" sans preuve). Le CV suit le format validé de `references/cv-tailoring.md` : profil à la 1re personne, puis des points « Domaine : verbe d'action + adjectifs liés à l'action + réalisation + chiffre ou finalité ». Pas d'accroche, pas de rubrique Atouts, pas de ligne « Ce que j'apporte ».
5. **Français impeccable.** Pas d'anglicismes inutiles. Accords, ponctuation, espaces insécables avant `:`, `;`, `?`, `!`, `»`. Vouvoiement systématique.
6. **Cohérence dates / lieu.** Penser à mettre la date du jour et la ville du candidat (par défaut : à demander si non mentionné dans la bio).
7. **Confidentialité.** Ne pas inclure de salaire actuel, NIR, date de naissance précise, situation familiale, photo si non fournie.

## Si on n'a pas accès au workspace ou au CV de référence

Workflow dégradé :
1. Demander au candidat de coller son CV (ou attacher le fichier) dans le chat
2. Demander la bio si elle n'est pas dans le CV
3. Continuer le workflow normalement, mais sortir les livrables à la racine de `<DOSSIER_CARRIERE>/` avec un nom explicite

## Liens vers les références

- **CV personnalisation** → `references/cv-tailoring.md`
- **Lettre de motivation FR (structure + exemples)** → `references/lettre-motivation-fr.md`
- **Email d'envoi de candidature** → `references/email-candidature.md`
- **Prépa entretien approfondie (3-5 pages)** → `references/prepa-entretien.md`
- **CV modèle validé (format et mise en page de référence)** → `assets/CV-Modele.docx` (non publié dans ce dépôt : la mise en forme est décrite dans `references/cv-tailoring.md`)
- **Contexte secteur (vocabulaire, régulateurs, certifs)** → `references/secteurs/<secteur>.md` (exemple fourni : `references/secteurs/finance-fr.md`)
