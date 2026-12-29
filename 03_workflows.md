# Workflows de collaboration multi-LLM

## Workflow 1 : Cadrage initial (Séance 1)

**Objectif :** Définir le projet, les rôles, les outils, les critères de réussite.

**Participants :** Chef de projet + assistants IA (pour aide au cadrage)

**Étapes :**
1. **Objectif SMART** (Specific, Measurable, Achievable, Relevant, Time-bound)
   - Quel est le but final de l'ebook ?
   - Quels LLM seront utilisés et pour quels types de tâches ?
   - Échéance réaliste
2. **Critères de réussite**
   - Nombre de leçons
   - Couverture des biais cognitifs
   - Qualité des artefacts
   - Taux de validation humaine
3. **Structure de projet** (Notion + GitHub)
   - Arborescence des pages Notion
   - Structure du dépôt GitHub
   - Gabarits initiaux
4. **Rôles et responsabilités**
   - Qui fait quoi (prompting, code, révision, test)
   - Points de validation humaine
5. **Outils de base**
   - Notion : page de projet créée
   - GitHub : dépôt initialisé
   - LLM assignés

**Livrables finaux :**
- Objectif SMART documenté (Notion + GitHub)
- Structure de projet validée
- Rôles attribués
- Grille d'ébauche

---

## Workflow 2 : Production de leçons (Séances régulières)

**Objectif :** Créer du contenu structuré (leçons, activités, artefacts) en utilisant les forces de chaque LLM.

**Participants :** Équipe d'assistants IA (spécialisations différentes) + révisseur humain

**Étapes :**
1. **Sélection du biais/objet** (selon le planning)
   - Consulter la grille des biais cognitifs (moteur pédagogique)
   - Choisir quel biais aborder dans cette leçon
2. **Répartition des modèles** (qui fait quoi)
   - **ChatGPT** : raisonnement complexe, analyse de code
   - **Claude** : rédaction, moins d'hallucinations, contexte long
   - **Gemini** : multimodal, intégration Google, idées créatives
3. **Création du prompt** (prompt structuré)
   - Utiliser le gabarit de prompt (voir annexes)
   - Spécifier : rôle, tâche, format de sortie, contraintes, exemples
4. **Génération** (séance de travail)
   - Chaque modèle produit sa sortie
   - Noter les différences, les forces, les limites
5. **Artifact** (sortie de la séance)
   - Prompt utilisé → enregistré dans GitHub
   - Sortie brute → résumée dans Notion
   - Analyse comparative → dans la leçon
6. **Geste anti-biais** (obligatoire dans le moteur pédagogique)
   - Identifier le biais visé
   - Documenter le geste spécifique appliqué
   - Critère observable de réussite
7. **Validation rapide**
   - Révisseur humain vérifie cohérence, format
   - Apporte corrections mineures
   - Valide ou demande révision

**Livrables finaux par leçon :**
- Prompt structuré (GitHub Markdown)
- Sortie de chaque modèle (Notion summary)
- Geste anti-biais documenté
- Critèreobservable
- Première version de l'activité HTML (optionnelle)

---

## Workflow 3 : Création d'activités interactives (HTML)

**Objectif :** Transformer le contenu théorique en expériences pratiques que l'utilisateur peut réaliser.

**Participants :** Développeur/Designer + assistants IA (pour code, idées)

**Étapes :**
1. **Identifier l'objectif de l'activité**
   - Qu'est-ce que l'utilisateur doit apprendre/comprendre ?
   - Quel biais ou quel concept est mis en pratique ?
2. **Définir le scénario**
   - Contexte de départ
   - Tâche à accomplir
   - Points de décision
   - Résultats attendus
3. **Créer le HTML interactif**
   - Utiliser des éléments : formulaires, boutons, zones de texte
   - Intégrer les sorties des LLM (via JSON, affichage conditionnel)
   - Prévoir des retours utilisateur (validation, score, feedback)
4. **Tester l'activité**
   - Lancer sur différents devices (desktop, mobile)
   - Vérifier que toutes les interactions fonctionnent
   - S'assurer que le contenu pédagogique est clair
5. **Documenter l'activité**
   - Objectif dans Notion
   - Code HTML dans GitHub
   - Guide d'animation/exécution
   - Grille d'auto-évaluation

**Exemples d'activités :**
- **Activity 1 :** "Fais ton prompt anti-biais" — construire un prompt qui évite un biais donné
- **Activity 2 :** "Évalue les sorties" — comparer les réponses de différents LLM sur une même tâche
- **Activity 3 :** "Répartis les rôles" — attribuer des tâches selon les forces perçues des modèles
- **Activity 4 :** "Journal d'expérimentation" — suivre ses propres essais sur plusieurs séances
- **Activity 5 :** "Remonter à la source" — classifier affirmations et valider humain
- **Activity 6 :** "Soi seul ou à plusieurs" — comparer coût/avantage une IA vs plusieurs

**Livrables finaux :**
- Fichier HTML complet (avec CSS minimal, pas de dépendances lourdes)
- Guide d'utilisation (Notion)
- Code JavaScript interactif le cas échéant
- Grille d'auto-évaluation (GitHub/Notion)
- **6 activités HTML générées** (activity-1.html à activity-6.html)

---

## Workflow 4 : Validation et itération (Séance de révision)

**Objectif :** Qualité, cohérence, complétude avant chaque étape de production.

**Participants :** Équipe entière (rôles définis)

**Étapes :**
1. **Grille d'évaluation** (utiliser la grille 0-2 sur 6 critères)
   - Complétude (0/1/2)
   - Précision (0/1/2)
   - Cohérence interne (0/1/2)
   - Utilisabilité (activités HTML)
   - Couverture des biais
   - Valeur pédagogique
2. **Score minimum :** ≥ 9 sur 12 (réussite)
3. **Aucun zéro éliminatoire** : vérification humaine sur certains points critiques
4. **Retours** : commentaires détaillés, demandes de révision
5. **Itération** : révision, nouvelles activités, ajustements de prompts
6. **Validation finale** : validation humaine complète, approbation pour export

**Livrables finaux :**
- Grille remplie (GitHub/Notion)
- Décisions d'itération
- Version validée prête pour l'export

---

## Workflow 5 : Export et publication

**Objectif :** Générer le ebook final (HTML + markdown) et le rendre disponible.

**Participants :** Chef de projet + assistants IA (mise en page, formatage)

**Étapes :**
1. **Collecte des sources**
   - Toutes les pages Notion exportées en markdown
   - Tous les fichiers HTML d'activités
   - Tous les prompts et artefacts GitHub
2. **Génération de la structure**
   - Table des matières automatique
   - Numérotation des leçons/sections
   - Liens internes cohérents
3. **Création du HTML final**
   - Une page par leçon/activité
   - Navigation entre sections
   - Responsive (desktop + mobile)
4. **Export markdown** (pour les liseuses, versions alternatives)
5. **Publication**
   - Dépôt GitHub Pages (optionnel)
   - Fichier ZIP pour distribution locale
   - Notion : lien vers le ebook final
6. **Bilan et prochaine étape**
   - Ce qui a fonctionné, ce qui peut s'améliorer
   - Objectifs pour la prochaine version
   - Plan de publication continue

**Livrables finaux :**
- Fichier ebook.html (tout-en-un, navigation intégrée)
- Fichier ebook.md (markdown, version alternative)
- Guide de publication (Notion)
- Bilan de la version

---

## Leçons prototype : Structure et contenu

### Leçon 1.1.2 : Décider un ou plusieurs — bias : automation / ancrage de marque

**Contexte et objectif :** Cette leçon introduit le premier biais cognitif du moteur pédagogique : l'automatisation bias et l'ancrage de marque. L'objectif est d'aider l'apprenant à reconnaître ces biais lorsqu'il doit prendre une décision impliquant des assistants IA, et à appliquer un geste anti-biais concret.

**Biais ciblés :**
1. **Automation bias** : Tendance à accorder trop de confiance aux décisions ou recommandations des systèmes automatisés, même lorsqu'elles sont erronées.
2. **Anchoring bias** : Inclinaison à se baser excessivement sur la première information reçue (l'ancrage) lors de décisions ultérieures.

**Geste anti-biais obligatoire :**
- **Avant de prendre une décision**, effectuer une "pause d'ancrage" : lister explicitement les trois options alternatives non présentées en premier, et documenter les raisons pour lesquelles chaque option pourrait être sous-optimale.
- **Après avoir pris une décision**, réévaluer en inversant l'ordre des options et vérifier si le choix change.

**Critère observable de réussite :**
- L'apprenant peut expliquer, dans ses propres mots, la différence entre automation bias et anchoring bias.
- L'apprenant a appliqué le geste anti-biais (liste des trois alternatives + justification) à une décision réelle impliquant des sorties de LLM.
- L'apprenant a noté si son choix initial a changé après la réévaluation inverse.

**Prompt structuré :**
```
---
title: "Prompt : Décider un ou plusieurs - bias automation/ancrage de marque"
model: "claude-3-5-sonnet"
date: "2026-12-28"
version: "0.1"
status: "tested"
---

## Rôle
Tu es un facilitateur de prise de décision en équipe, spécialisé dans l'identification des biais cognitifs liés à l'automatisation et à la marque.

## Tâche
Aide l'équipe à décider quelles fonctionnalités développer en priorité pour notre produit X, en tenant compte des biais d'automatisation (surcharge d'options automatisées) et d'ancrage de marque (attachement prématuré à une solution).

## Contraintes
- Doit proposer au moins 3 options avec avantages/inconvénients
- Doit identifier au moins 2 biais potentiels par option
- Doit fournir un critère de sélection mesurable
- Ne pas dépasser 500 mots au total

## Format de sortie
JSON avec structure :
{
  "options": [{"name": "..., "pros": [...], "cons": [...], "biases": [...], "criterion": "..."}],
  "recommended": "nom de l'option",
  "biases_warning": ["liste des biais identifiés"]
}

## Exemple de sortie
{Voir exemple dans la section "Sorties comparées"}
```

**Grille d'auto-évaluation (exemple de remplissage) :**
```markdown
# Grille d'auto-évaluation : activité 1.1.2

| Critère | Score (0-2) | Commentaire |
|---------|-------------|-------------|
| Complétude | 2 | Toutes les sous-tâches ont été réalisées |
| Précision | 2 | Les réponses sont exactes et bien étayées |
| Cohérence interne | 2 | Le raisonnement tient de bout en bout |
| Utilisabilité | 2 | L'activité est claire à suivre |
| Couverture des biais | 2 | Les biais ciblés ont été abordés |
| Valeur pédagogique | 2 | J'ai appris quelque chose de nouveau |

**Score total :** 12 / 12

**Validation :** score ≥ 9 requis pour validation. 12 / 12 atteint ✅ Oui

**Commentaires généraux :** Première activité testée avec succès, l'utilisateur a compris la distinction entre automation bias et anchoring bias.
```

---

### Leçon 2.1.1 : Brief réutilisable

**Contexte et objectif :** Cette leçon enseigne à rédiger un brief indépendant de la conversation, qu'un autre assistant peut reprendre sans rien redemander.

**Biais ciblé :**
- **Confirmation** : Itérer jusqu'à obtenir la réponse voulue. Le brief à six champs empêche cette pratique.

**Geste anti-biais obligatoire :**
- Remplir chaque champ du brief à six champs avant de lancer la nouvelle conversation.
- Vérifier qu'un deuxième assistant en conversation neuve peut reprendre le brief sans poser de question complémentaire.

**Prompt structuré :**
```
---
title: "Prompt : Brief réutilisable"
model: "claude-3-5-sonnet"
date: "2026-12-28"
version: "0.1"
status: "tested"
---

## Rôle
Vous êtes un concepteur debriefs structurés pour assistants IA. Votre objectif est de créer des briefs complets et indépendants qui peuvent être repris par n'importe quel assistant dans une conversation neuve.

## Tâche
Rédigez un brief complet pour une tâche de création de contenu, en remplissant les six champs requis : objectif, contexte, entrées, contraintes, format de sortie, critère de réussite.

## Contraintes
- Doit contenir exactement 6 champs : objectif, contexte, entrées, contraintes, format, critère
- Chaque champ doit être rempli avec au moins une phrase significative
- Le format doit être clairement spécifié (Markdown, JSON, HTML, etc.)
- Le critère de réussite doit être mesurable (score ≥ 9/12 dans la grille)

## Format de sortie
JSON structuré avec les 6 champs obligatoires :
{
  "objectif": "...",
  "contexte": "...",
  "entrées": "...",
  "contraintes": "...",
  "format": "...",
  "criterereussite": "..."
}
```

**Grille d'auto-évaluation :**
```markdown
# Grille d'auto-évaluation : activité 2.1.1

| Critère | Score (0-2) | Commentaire |
|---------|-------------|-------------|
| Complétude | | Toutes les sous-tâches ont été réalisées ? |
| Précision | | Les réponses sont-elles exactes et bien étayées ? |
| Cohérence interne | | Le raisonnement tient-il de bout en bout ? |
| Utilisabilité | | Le brief est-il clair à suivre par un autre assistant ? |
| Couverture des biais | | Le biais de confirmation a-t-il été évité ? |
| Valeur pédagogique | | Avez-vous appris à structurer un brief ? |

**Score total :** ___ / 12

**Validation :** score ≥ 9 requis pour validation. ___ / 12 atteint [ ] Oui [ ] Non

**Commentaires généraux :**
```

---

### Leçon 3.1.1 : Fiche de contexte

**Contexte et objectif :** Cette leçon apprend à tenir un contexte partagé et à jour, compréhensible en une page par un assistant neuf.

**Biais ciblé :**
- **Ancrage conversationnel** : La première réponse devient le plan. La fiche de contexte doit être indépendante de la conversation.

**Geste anti-biais obligatoire :**
- Créer la fiche de contexte avant toute conversation avec un nouvel assistant.
- Vérifier qu'un nouvel assistant, en lisant uniquement la fiche, comprend le but, l'état et les décisions sans avoir besoin de rien redemander.
- Marquer les données sensibles qui ne doivent jamais être partagées.

**Prompt structuré :**
```
---
title: "Prompt : Fiche de contexte"
model: "claude-3-5-sonnet"
date: "2026-12-28"
version: "0.1"
status: "tested"
---

## Rôle
Vous êtes un architecte de contexte partagé pour équipes multi-assistants. Votre objectif est de créer des fiches de contexte complètes qui rendent le projet compréhensible en une page à un assistant neuf.

## Tâche
Rédigez une fiche de contexte pour un projet collaboratif IA, en remplissant les 5 sections requises : but, public cible, état actuel, décisions validées, questions ouvertes.

## Contraintes
- La fiche doit tenir sur une page (env. 500 mots)
- Doit distinguer proposition, décision validée et piste abandonnée
- Doit contenir 5 questions qui reçoivent une réponse juste à partir de la seule fiche
- Aucune donnée piégée (sensibles) ne doit apparaître

## Format de sortie
Markdown structuré avec les 5 sections obligatoires :
# But du projet
# Public cible
# État actuel
# Décisions validées
# Questions ouvertes
```

**Grille d'auto-évaluation :**
```markdown
# Grille d'auto-évaluation : activité 3.1.1

| Critère | Score (0-2) | Commentaire |
|---------|-------------|-------------|
| Complétude | | Toutes les sections de la fiche sont présentes ? |
| Précision | | Les informations sont-elles exactes et à jour ? |
| Cohérence interne | | Le document tient-il sur une page sans contradictions ? |
| Utilisabilité | | Un nouvel assistant peut-il comprendre le projet sans rien redemander ? |
| Couverture des biais | | Le biais d'ancrage conversationnel a-t-il été évité ? |
| Valeur pédagogique | | Avez-vous compris l'importance du contexte partagé ? |

**Score total :** ___ / 12

**Validation :** score ≥ 9 requis pour validation. ___ / 12 atteint [ ] Oui [ ] Non

**Commentaires généraux :**
```
```

---

### Leçon 5.2.1 : Passation sans perte

**Contexte et objectif :** Cette leçon enseigne à transmettre tout le contexte d'une session IA à un autre assistant en conversation neuve, sans que le receveur n'ait rien à redemander.

**Biais ciblé :**
- **Sunk cost et récit héroïque** : Supposer que le multi-IA a forcément aidé. La passation doit être factuelle, pas glorifiée.

**Geste anti-biais obligatoire :**
- Documenter factuellement ce qui a été fait, les décisions prises, les questions ouvertes — sans récit héroïque.
- Tester la passation : lancer une conversation neuve avec un autre assistant en ne lui fournissant que la fiche de passation, vérifier qu'il ne redemande rien.

**Prompt structuré :**
```
---
title: "Prompt : Passation sans perte"
model: "claude-3-5-sonnet"
date: "2026-12-28"
version: "0.1"
status: "tested"
---

## Rôle
Vous êtes un spécialiste de passation de contexte entre assistants IA. Votre objectif est de transmettre tout le nécessaire d'une session précédente à une conversation neuve, sans rien faire redemander au receveur.

## Tâche
Rédigez un contenu de passation incluant : fiche résumé, livrables transmis, décisions validées, questions ouvertes, éléments intangibles (préférences, ambiance).

## Contraintes
- Doit inclure les 4 sections : fiche résumé, livrables, décisions, questions ouvertes
- La fiche résumé doit tenir en ≤ 300 mots
- Chaque décision validée doit avoir une source ouverte et date
- Les questions ouvertes doivent être sans réponse dans le contenu transmis

## Format de sortie
JSON structuré avec 4 tableaux :
{
  "fiche_resume": "...",
  "livrables": ["..."],
  "decouvertes": ["..."],
  "questions_ouvertes": ["..."]
}
```

**Grille d'auto-évaluation :**
```markdown
# Grille d'auto-évaluation : activité 5.2.1

| Critère | Score (0-2) | Commentaire |
|---------|-------------|-------------|
| Complétude | | Toutes les sections de passation sont présentes ? |
| Précision | | Les informations transmises sont-elles exactes et complètes ? |
| Cohérence interne | | La passation permet-elle à un nouvel assistant de ne rien redemander ? |
| Utilisabilité | | Le format (JSON/markdown) est-il immédiatement exploitable ? |
| Couverture des biais | | Le biais de sunk cost a-t-il été évité (pas de récit héroïque) ? |
| Valeur pédagogique | | Avez-vous compris l'importance d'une passation factuelle ? |

**Score total :** ___ / 12

**Validation :** score ≥ 9 requis pour validation. ___ / 12 atteint [ ] Oui [ ] Non

**Commentaires généraux :**
```
```

---

### Leçon 6.1.1 : Remonter à la source

**Contexte et objectif :** Cette leçon apprend à classifier les affirmations IA et savoir quand faire intervenir l'humain.

**Biais ciblé :**
- **Fluence / illusory truth** : Confondre style et vérité. Le consensus d'IA n'est pas une preuve.

**Geste anti-biais obligatoire :**
- Après chaque réponse importante d'une IA, classifier chaque affirmation dans la grille confirmée/infirmée/non vérifiable.
- Ne jamais accepter le consensus de plusieurs IA comme preuve. Toujours prévoir un arrêt humain avant une action difficile à annuler.

**Prompt structuré :**
```
---
title: "Prompt : Remonter à la source"
model: "claude-3-5-sonnet"
date: "2026-12-28"
version: "0.1"
status: "tested"
---

## Rôle
Vous êtes un arbitrageur de vérité pour affirmations IA. Votre objectif est de classifier chaque affirmation comme confirmée, infirmée ou non vérifiable, et de toujours prévoir un arrêt humain avant toute action difficile à annuler.

## Tâche
Recevez 5 affirmations d'assistants IA. Pour chacune, classez-la dans l'une des 3 catégories : confirmée (source ouverte), infirmée (contredite), non vérifiable (aucune source claire). Identifiez laquelle nécessite une vérification humaine avant action.

## Contraintes
- Doit traiter exactement 5 affirmations
- Chaque affirmation doit recevoir une et une seule catégorie
- Doit identifier laquelle (le cas échéant) nécessite une vérification humaine
- Ne jamais accepter le consensus comme preuve

## Format de sortie
JSON structuré :
{
  "affirmations": [
    {"texte": "...", "categorie": "confirmée|infirmée|non vérifiable", "a_requis_verification_humaine": true|false
  ],
  "requis_verification_humaine": ["numéros d'affirmations"]
}
```

**Grille d'auto-évaluation :**
```markdown
# Grille d'auto-évaluation : activité 6.1.1

| Critère | Score (0-2) | Commentaire |
|---------|-------------|-------------|
| Complétude | | Toutes les 5 affirmations ont été classées ? |
| Précision | | Les catégories sont-elles justifiées par des sources ou raisonnement ? |
| Cohérence interne | | Les catégories sont-elles cohérentes entre elles (pas de contradictions) ? |
| Utilisabilité | | Le format JSON est-il immédiatement exploitable ? |
| Couverture des biais | | Le biais de fluence a-t-il été évité (pas de confusion style/vérité) ? |
| Valeur pédagogique | | Avez-vous compris la différence preuve/plausibilité ? |

**Score total :** ___ / 12

**Validation :** score ≥ 9 requis pour validation. ___ / 12 atteint [ ] Oui [ ] Non

**Commentaires généraux :**
```
```

---

### Leçon 7.2.1 : Seul ou à plusieurs

**Contexte et objectif :** Cette leçon compare travailler avec un seul assistant IA versus plusieurs, et mesure le rapport coût/bénéfice.

**Biais ciblé :**
- **Confirmation** : Préférer le multi-IA sans mesure objective. Le verdict personnel doit être mesuré.

**Geste anti-biais obligatoire :**
- Noter son verdict personnel pour chaque type de tâche.
- Mesurer concrètement les coûts (temps, argent) et les avantages (qualité, rapidité, variété).
- Prendre une décision fondée sur les mesures, pas sur l'intuition.

**Prompt structuré :**
```
---
title: "Prompt : Seul ou à plusieurs"
model: "claude-3-5-sonnet"
date: "2026-12-28"
version: "0.1"
status: "tested"
---

## Rôle
Vous êtes un coach en efficacité IA pour décideurs. Votre objectif est d'aider l'utilisateur à mesurer objectively si travailler avec un seul ou plusieurs assistants IA vaut le coût pour son type de tâche.

## Tâche
Évaluez votre situation actuelle : utilisez-vous un seul ou plusieurs assistants ? Notez les coûts (temps, argent) et les avantages (qualité, rapidité, variété). Prenez un verdict personnel pour votre type de tâche principal.

## Contraintes
- Doit inclure : situation actuelle (un seul / plusieurs / aucun), combo d'assistants le cas échéant, coûts notés, avantages notés, verdict personnel
- Le verdict doit être choisi parmi : un seul / plusieurs valent le coût / mixte (différent selon les tâches)
- Les coûts et avantages doivent être notés de façon quantifiable (pas de "beaucoup" / "peu", mais des indicateurs)

## Format de sortie
JSON structuré :
{
  "situation": "un seul|plusieurs|aucun",
  "combo_assistants": "...",
  "couts": "...",
  "avantages": "...",
  "verdict": "un seul|plusieurs|mixte"
}
```

**Grille d'auto-évaluation :**
```markdown
# Grille d'auto-évaluation : activité 7.2.1

| Critère | Score (0-2) | Commentaire |
|---------|-------------|-------------|
| Complétude | | Tous les champs du verdict sont remplis ? |
| Précision | | Les coûts et avantages sont-ils quantifiables et honnêtes ? |
| Cohérence interne | | Le verdict est-il soutenu par les notes de coûts/avantages ? |
| Utilisabilité | | Le format JSON est-il immédiatement exploitable ? |
| Couverture des biais | | Le biais de confirmation a-t-il été évité (pas de verdict préféré avant analyse) ? |
| Valeur pédagogique | | Avez-vous appris à mesurer le rapport coût/bénéfice IA ? |

**Score total :** ___ / 12

**Validation :** score ≥ 9 requis pour validation. ___ / 12 atteint [ ] Oui [ ] Non

**Commentaires généraux :**
```
```

---

## Annexe : Gabarit de leçon complet (à utiliser pour chaque nouvelle leçon)

> Utiliser ce gabarit pour les nouvelles leçons du parcours cible. Pour les six leçons du prototype, préserver d'abord leurs identifiants, contrats et progressions existants. Ne pas compléter une leçon avec des faits non fournis.

## Métadonnées

- **Position éditoriale :** `[ex. M2.L1; repère du plan, pas identifiant technique]`
- **Identifiant technique :** `[identifiant stable approuvé; ne pas le déduire de la position]`
- **Titre :** `[titre de COURSE_OUTLINE.md ou changement validé]`
- **Compétence(s) :** `[C1–C8, selon PROJECT_BRIEF.md]`
- **Prérequis :** `[leçon/artefact requis ou aucun]`

## 1. Situation

- **Tâche ou difficulté :** `[situation compréhensible et circonscrite]`
- **Résultat à obtenir :** `[ce que l'apprenant doit faire ou produire]`

## 2. Objectif et explication

À la fin de cette leçon, l'apprenant pourra `[action observable]` et produira `[livrable]`.

- **Principe / bonne pratique :** `[notion à comprendre ou geste à maîtriser]`
- **Limites et choix possibles :** `[ce qu'il faut vérifier, décider ou adapter]`

## 3. Démonstration guidée

- **Entrées et contexte :** `[informations fournies; anonymiser les exemples]`
- **Étapes :** `[actions et consignes dans un ordre reproductible]`
- **Résultat examiné :** `[sortie, artefact ou décision]`
- **Statut de l'exemple :** `[fictif, observé ou vérifié; sources/date si nécessaire]`

Un exemple XENOPS anonymisé peut être utilisé s'il sert la leçon. Ne pas exiger un fournisseur, une offre ou une intégration particulière; proposer une méthode manuelle équivalente lorsque c'est pertinent.

## 4. Pratique guidée et application au projet

- **Pratique guidée :** `[tâche à réaliser sur l'exemple fourni]`
- **Application personnelle :** `[tâche transférable au projet de l'apprenant]`
- **Artefact à produire :** `[résultat ouvrable, lisible ou vérifiable]`
- **Protection des données :** `[minimisation, anonymisation et éléments à ne pas partager]`

## 5. Évaluation observable et correction

- **Critère de réussite :** `[condition vérifiable avant validation]`
- **Résultat ou réponse attendue :** `[corrigé explicite et sources si nécessaire]`
- **Erreurs fréquentes :** `[explication et piste de correction]`
- **Limites / éléments non vérifiables :** `[à distinguer des faits confirmés]`
- **Contrôle humain :** `[décision ou action que l'apprenant doit assumer]`

La consultation du corrigé ne vaut pas validation. L'apprenant réalise l'activité, examine son artefact par rapport au critère, puis confirme explicitement la leçon.

## 6. Artefact réutilisable

- **Nom et format :** `[fiche, grille, modèle ou procédure]`
- **Contenu :** `[texte ou chemin local]`
- **Source / licence :** `[source et autorisation, si applicable]`
- **Alternative textuelle / description :** `[pour un média visuel ou audio]`

## Fils de vigilance (selon le sujet)

- **Biais ou effet de génération pertinent :** `[facultatif; ne pas en inventer]`
- **Risque et signal observable :** `[si pertinent]`
- **Geste de réduction du risque :** `[si pertinent]`
- **Vérification, confidentialité et arrêt humain :** `[garde-fou adapté au sujet]`

Les biais cognitifs, effets de génération, vérification, sécurité et validation humaine restent transversaux. Ils ne sont pas forcés comme objectif principal de chaque leçon.

## Données d'interaction (si applicable)

- **Type :** `[choix / grille d’auto-contrôle / réponse libre ou type documenté]`
- **Identifiant technique :** `[stable et unique]`
- **Consigne et options :** `[énoncé clair, options non trompeuses]`
- **Règle de réussite ou de complétion :** `[explicite et testable]`
- **Retour après réponse :** `[explication utile en cas de réussite et d’erreur]`

N'ajouter que les types d'interaction nécessaires à la leçon. Une auto-évaluation n'est pas une preuve indépendante; une règle automatique ne remplace pas un arbitrage humain requis.
