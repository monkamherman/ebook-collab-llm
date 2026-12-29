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

**Livrables finaux :**
- Fichier HTML complet (avec CSS minimal, pas de dépendances lourdes)
- Guide d'utilisation (Notion)
- Code JavaScript interactif le cas échéant
- Grille d'auto-évaluation (GitHub/Notion)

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

**Critèreobservable de réussite :**
- L'apprenant peut expliquer, dans ses propres mots, la différence entre automation bias et anchoring bias.
- L'apprenant a appliqué le geste anti-biais (liste des trois alternatives + justification) à une décision réelle impliquant des sorties de LLM.
- L'apprenant a noté si son choix initial a changé après la réévaluation inverse.

**Prompt structuré à utiliser (à stocker dans GitHub) :**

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

**Activité pratique associée (HTML) :**
- Fichier : `04_activities/activity-1.html`
- L'utilisateur doit choisir parmi 3 options et justifier son choix en tenant compte des deux biais
- L'activité force l'utilisateur à identifier quel biais il risque de rencontrer et à appliquer le geste anti-biais

**Grille d'auto-évaluation (à remplir après l'activité) :**

```markdown
# Grille d'auto-évaluation : leçon 1.1.2

| Critère | Score (0-2) | Commentaire |
|---------|-------------|-------------|
| Complétude | | Toutes les sous-tâches de l'activité ont-elles été réalisées ? |
| Précision | | Les descriptions des biais sont-elles exactes ? |
| Cohérence interne | | Le raisonnement tient-il de bout en bout ? |
| Couverture des biais | | Les deux biais (automation + anchoring) ont-ils été abordés ? |
| Valeur pédagogique | | Avez-vous compris la différence entre les deux biais ? |

**Score total :** ___ / 10

**Validation :** score ≥ 7 requis pour passer à la leçon suivante. ___ / 10 atteint [ ] Oui [ ] Non

**Commentaires :** ...
```

**Prochaine leçon :** 2.1.1 - Brief réutilisable — bias : confirmation

---

## Leçons à venir (plan sommaire)

| Numéro | Titre | Biais principal | Objectif clé |
|--------|-------|----------------|-------------|
| 1.1.2 | Décider un ou plusieurs | Automation / ancrage de marque | Reconnaître et contourner ces biais dans la décision |
| 2.1.1 | Brief réutilisable | Confirmation | Structurer lesbriefs qui réduisent le biais de confirmation |
| 3.1.1 | Fiche de contexte | Ancrage conversationnel | Documenter le contexte sans biais d'ancrage |
| 5.2.1 | Passation sans perte | Disponibilité du contexte, triangulation | S'assurer que le contexte est transmis sans perte ni distorsion |
| 6.1.1 | Remonter à la source | Fluence, complaisance, authority | Identifier la source réelle des informations et éviter l'autoritarisme |
| 7.2.1 | Seul vs plusieurs | Sunk cost, récit multi-IA | Éviter le coût irrécupérable et les récits cohérents mais faux |

Chaque leçon suit le même modèle : biais ciblé + geste anti-biais + prompt structuré + activité HTML + grille d'auto-évaluation.

**Règle d'or :** Aucune leçon ne doit être rédigée tant que le Bloc A (cadrage final) n'est pas coché dans Notion. Cela garantit que toutes les leçons s'inscrivent dans un objectif SMART cohérent et validé par l'équipe.