# Personnalisation du CV pour une offre — format validé (déc. 2026)

## Principe

Le CV de référence est la matière première. Il ne se réécrit pas, il se **réagence et se rephrase** pour chaque offre.

Le CV fonctionne comme une **carte de visite** et une **première lettre de motivation** : chaque point d'expérience dit **ce qui a été réalisé**, **avec quelle qualité** (adjectifs, adverbes) et **pour quel résultat** (chiffre ou finalité). Il tient sur **une page**.

## Structure exacte

```
[PRÉNOM NOM]
[Titre = intitulé du poste visé]
[Email] | [Téléphone] | [Ville]

PROFIL
[Mini-pitch de 4 phrases à la 1re personne]

EXPÉRIENCES PROFESSIONNELLES
[Intitulé du poste] | [Entreprise, Ville]                  [mois AAAA – mois AAAA]
• Domaine : Verbe d'action + adjectifs/adverbes + réalisation + chiffre ou finalité.
• …

FORMATION
COMPÉTENCES (Métier / Outils / Certifications / Langues / Centres d'intérêt)
```

Ce qu'il n'y a **pas** (choix validés par le candidat) :
- pas de phrase d'accroche sous le titre
- pas de rubrique « Atouts » : les qualités sont intégrées dans les points d'expérience
- pas de phrase descriptive en italique sous l'intitulé des postes
- pas de ligne « → Ce que j'apporte »

## Profil

4 phrases courtes, **à la 1re personne** :
1. Qui je suis (parcours)
2. Ce que j'ai fait de marquant (2-3 réalisations fortes)
3. Ce que j'apporte à une direction / au poste visé (vocabulaire de l'offre)
4. Ce que je cherche

## Points d'expérience — la règle centrale

Format de chaque point :

**`Domaine :`** + **verbe d'action fort au participe passé, sans « j'ai »** + **adjectifs / adverbes qui qualifient l'action** + **réalisation concrète** + **chiffre ou finalité en fin de phrase**.

### 1. Le domaine (en gras, suivi de « : »)
Un intitulé **général**, qui ressemble aux missions des offres visées, et non le nom précis du chantier. Le détail technique (réglementation, outils, méthodes…) passe dans la phrase pour garder les mots-clés ATS.

Exemple de domaines pour une recherche Chief of Staff (à remplacer par ceux de son métier) : Réglementation & conformité · Courtage & partenariats bancaires · Finance & structuration · Pilotage & aide à la décision · Data & modélisation · Outils & automatisation · Croissance & acquisition · Juridique & risques · Protection des données · Travail transverse · Droit & procédure.

**À chaque candidature : réordonner les points selon l'ordre des missions de l'offre.**

### 2. Le verbe d'action (sur le modèle anglo-saxon « Spearheaded / Orchestrated / Championed »)
Porté de bout en bout · Orchestré · Conçu · Développé · Bâti · Piloté · Structuré · Mené · Assuré · Pris en charge · Rédigé.

### 3. Les adjectifs et adverbes — liés à l'action, jamais au caractère
Exemples validés : dispositif *complet* · mené *avec succès* · pitch *ciblé* · dataroom *exhaustive* · reporting *clair et régulier* · scoring *fin* · *de manière objective* · bâti *avec succès* · campagnes *ciblées* · public *exigeant* · veille *rigoureuse* · *avec attention* · souci *méticuleux* · *efficacement* · *méthodiquement* · *avec rigueur*.

Max 2 par point. À bannir : dynamique, motivé, passionné, polyvalent sans preuve, force de proposition, innovant.

### 4. Le chiffre ou la finalité (en fin de phrase)
Toujours terminer par ce que la réalisation a produit ou permis : un chiffre réel, l'obtention d'un résultat, ou l'usage concret (« pour justifier les décisions de crédit… »). La qualification est **liée au chantier dont elle parle** : jamais une phrase générale plaquée en fin de point.

### Exemples (format illustré, contenu fictif)
- **Réglementation & conformité :** Porté de bout en bout le dossier d'agrément auprès du régulateur en concevant un dispositif complet de procédures LCB-FT, et mené avec succès le dialogue avec l'autorité jusqu'à l'obtention de l'agrément.
- **Pilotage & aide à la décision :** Conçu un reporting KPI clair et régulier, sur lequel la direction s'appuyait pour arbitrer l'allocation des moyens humains et du budget marketing.
- **Outils & automatisation :** Bâti avec succès le CRM et automatisé les process via API, du cadrage à la mise en service, pour centraliser le suivi des dossiers et supprimer les tâches manuelles répétitives.

## Données de référence validées (à ne pas modifier)

Dans la version privée du skill, cette section liste les faits figés du candidat : intitulés de postes, employeurs et dates, diplômes, chiffres validés (avec la consigne de formuler sa contribution sans laisser entendre qu'il a tout réalisé seul) et centres d'intérêt. Remplir avec les siens :

- **[Employeur 1]** : « [Intitulé exact] » — [Ville] — [mois AAAA – mois AAAA]
- **[Employeur 2]** : « [Intitulé exact] » — [mois AAAA – mois AAAA]
- **Formation** : [Diplômes, écoles, années]
- **Chiffres validés** : [chiffres réels uniquement]
- **Centres d'intérêt** : [à compléter]

## Ce qu'on modifie à chaque candidature
1. Le titre (intitulé exact du poste visé)
2. Le profil (phrase 3 réécrite avec le vocabulaire de l'offre)
3. L'ordre des points d'expérience (selon les missions de l'offre)
4. Le wording des réalisations, si un terme de l'offre est exact
5. Les compétences mises en avant

## Ce qu'on ne modifie jamais
- Dates, employeurs, intitulés validés ci-dessus, diplômes, certifications
- Les chiffres : on peut en sortir ou en cacher, jamais en inventer
- Aucun adjectif ne doit suggérer une réalisation absente du CV de référence ou de la bio

## Mise en forme (python-docx ou docx-js via le skill docx)
- A4, marges 1,5 cm, Calibri, corps 10 pt, **texte justifié partout**
- Nom 17 pt gras bleu foncé (#1F3A5F), titre 12 pt gras
- Titres de section en capitales, gras, bleu foncé, avec un filet gris fin dessous
- Ligne de poste : intitulé en gras | entreprise en gris, dates alignées à droite (tabulation droite)
- Points : puce, domaine en gras suivi de « : » (espace insécable avant les deux-points), puis la phrase en normal
- Vérifier le rendu PDF : **une page stricte**
