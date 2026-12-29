# Étape 1 : État des lieux de XenoMind existant

## 1.1 Ce qui existe réellement (factuel)

### Page Notion principale
- **Titre :** "XenoMind — Diriger une équipe d'IA"
- **URL :** https://app.notion.com/p/XenoMind-Diriger-une-quipe-d-IA-43cd35d8898a81bca387e5d2f07eb6f5
- **Créée :** 20 déc. 2026
- **Dernière modification :** 24 déc. 2026
- **Propriétaire :** Herman Moukam (user ID: 13bd872b-594c-81db-87f8-0002e90a6a34)
- **Espace :** "Espace de Herman Moukam" (workspace ID: 66cd35d8-898a-81cd-b3e3-0003cabdc838)

### Structure du projet (vue actuelle)

**Blocs principaux identifiés dans Notion :**

1. **Bloc A — Cadrage livrable** : objectif SMART, promesse commerciale, brief XENOPS 1 page, gabarit de leçon
2. **Bloc B — Artefacts transverses (moteur biais)** : six leçons prototype avec biais ciblés, objectifs et gestes anti-biais
3. **Bloc C — Six leçons prototype** (ordre de production) :
   - 1.1.2 : Décider un ou plusieurs — bias : automation / ancrage de marque
   - 2.1.1 : Brief réutilisable — bias : confirmation
   - 3.1.1 : Fiche de contexte — bias : ancrage conversationnel
   - 5.2.1 : Passation sans perte — bias : disponibilité du contexte, triangulation
   - 6.1.1 : Remonter à la source — bias : fluence, complaisance, authority (cas piégé obligatoire)
   - 7.2.1 : Seul vs plusieurs — bias : sunk cost, récit multi-IA
4. **Bloc D — Coque applicative** : parallèle dès qu'une leçon existe
5. **Moteur pédagogique** : chaque leçon attaque au moins un biais nommé, avec un geste anti-biais et un critère observable

### Objectif SMART (version travail)
- D'ici au **18 janvier 2027**, produire une V1 complète et exploitable de l'ebook qui explique comment organiser la collaboration entre ChatGPT, Claude, Gemini et des assistants complémentaires en utilisant leurs offres gratuites, à partir d'expérimentations documentées sur deux projets réels.
- Critères de réussite : manuscrit V1 couvrant architecture de collaboration, circulation du contexte, répartition des rôles, contrôle qualité et limites des offres gratuites
- Deux études de cas documentées (logicielle et produit numérique/commercialisation)
- Au moins trois workflows reproductibles avec entrées, sorties, rôles des assistants et points de validation humaine
- Matrice datée des fonctions, quotas et restrictions vérifiés sur offres gratuites
- Kit annexe : brief de projet, fiche de rôle IA, format de passation et journal d'expérimentation

### Six leçons prototype (telles qu'existentes dans la structure) :
1. **1.1.2** : Décider un ou plusieurs — bias : automation / ancrage de marque
   - Geste anti-biais : liste des 3 alternatives + justification
   - Critère observable : décision réévaluée après inversion ordre options
2. **2.1.1** : Brief réutilisable — bias : confirmation
3. **3.1.1** : Fiche de contexte — bias : ancrage conversationnel
4. **5.2.1** : Passation sans perte — bias : disponibilité du contexte, triangulation
5. **6.1.1** : Remonter à la source — bias : fluence, complaisance, authority (cas piégé obligatoire)
   - Règle : pas de leçon 6.1.1 sans cas piégé + corrigé (sinon C7 reste déclaratif)
6. **7.2.1** : Seul vs plusieurs — bias : sunk cost, récit multi-IA

### Architecture technique (GitHub)
- Dépôt : `monkamherman/ebook-collab-llm`
- 7 fichiers Markdown pushés :
  - `00_cover.md` — Page de couverture
  - `01_intro.md` — Introduction
  - `02_architecture.md` — Architecture Notion + GitHub + Artifacts
  - `03_workflows.md` — 5 workflows + leçons prototype
  - `04_activities/activity-1.html` — Activité HTML interactive (1.1.2)
  - `05_artifacts.md` — Détail des artefacts, stockage Notion↔GitHub
  - `06_conclusion.md` — Bilan et perspectives
- Dossier `04_activities/` : contient activity-1.html (première activité testable)
- Branche `main` à jour avec tous les commits

### Compétences d'agent créées (4 nouvelles)
1. `sync-notion-github` : synchronisation temps réel Notion ↔ GitHub
2. `detect-conflicts` : détection de conflits avant qu'ils ne causent "casse"
3. `improve-workflows` : amélioration continue des workflows multi-LLM
4. `progress-tracker` : suivi de progression en temps réel

### Accès APIs (secrets stockés hors dépôt)
- **Notion :** token stocké de manière sécurisée via le système de secrets OpenClaw (ne jamais committer dans le dépôt)
- **GitHub :** PAT stocké de manière sécurisée via le système de secrets OpenClaw (ne jamais committer dans le dépôt)

### Objectif commercial actuel
- Version V1 pour le **18 janvier 2027**
- Public cible identifié initialement : indépendants non techniques, consultants, créateurs, petites structures utilisant déjà au moins un assistant IA
- Promesse pédagogique : "L'IA produit de la plausibilité. Ton job est de produire de la preuve."

## 1.2 Décisions validées (confirmed)
- Structure en 6 blocs du projet
- Moteur pédagogique avec biais+criteres observables+gestes anti-biais
- Objectif SMART avec échéance 18 janv. 2027
- 6 leçons prototype avec biais spécifiques
- Format ebook interactif (HTML + Markdown)
- Stockage double : Notion (mémoire) + GitHub (versioning)
- Grille d'évaluation 0-2 sur 6 critères, score ≥ 9 requis
- Aucun zéro éliminatoire en vérification humaine

## 1.3 Propositions encore ouvertes
- Promesse commerciale finale (non "figée" — alignée sur les 6 leçons réelles mais pas écrite définitif)
- Brief XENOPS sur une page (démo uniquement, pas de secrets)
- Gabarit unique de leçon final (biais ciblé + objectif + démo XENOPS + geste + critère + ressource réutilisable)
- Segment de clientèle définitif (encore ouvert à étude)
- Plateforme de commercialisation finale (Chariow étudié mais pas confirmé)
- Format pédagogique définitif (interactif actuellement, mais envisageable autres formats)

## 1.4 Anciennes orientations abandonnées
Aucune clairement identifiable — tout semble en construction, aucune version "dépréciée" détectée. Le projet semble démarré le 21 déc. 2026 (première séance de cadrage).

## 1.5 État technique actuel
- Application pédagogique interactive, conçue pour smartphone, fonctionne localement
- Format hybride : parties présentation (Markdown) + parties interactives (HTML)
- Dépendances minimales (pas de framework lourd, vanilla JS dans les activités)
- Déploiement possible : GitHub Pages (non encore configuré)
- Export possible : Markdown ↔ HTML

## 1.6 Fonctionnalités disponibles vs à terminer
### Disponibles ✅
- Structure projet en 6 blocs
- 6 leçons prototype avec biais+criteres+gestes
- Activité HTML interactive (1.1.2 testable)
- Grille d'auto-évaluation
- Workflows de cadrage, production, validation, export
- Objectif SMART avec échéance
- Stockage double Notion+GitHub
- 4 compétences d'agent de synchronisation/amélioration

### À terminer ⚠️
- Promesse commerciale finale non écrite
- Gabarit de leçon final non défini
- Segmentation clientèle définitive
- Plateforme de commercialisation choisie
- Toutes les 6 activités HTML (seule 1.1.2 réalisée)
- Test utilisateur réel des activités
- Validation grille d'évaluation sur activités réelles
- Version complète de l'ebook (V1)

## 1.7 Comparaison produit réel vs promesse
### Promesse actuelle : "Organiser la collaboration entre plusieurs LLM sur un projet"
### Produit réel :
- Ebook sur collaboration ChatGPT/Claude/Gemini avec offres gratuites
- Focus sur les biais cognitifs et gestes anti-biais
- Structure en 6 leçons avec objectifs mesurables
- Activités pratiques HTML
- Grille d'évaluation et critères de réussite

### Écarts identifiés :
- La promesse "collaboration entre plusieurs LLM" est présente mais le dispositif se concentre plus sur les **biais cognitifs** que sur les workflows collaboratifs techniques
- L'aspect "utilisable sur smartphone" est revendiqué mais n'a pas été testé utilisateur sur devices réels
- L'offre "offres gratuites" est mentionnée mais les quotas/limits réels n'ont pas été documentés dans une matrice vérifiée
- L'objectif "deux études de cas" n'est toujours pas réalisé (toujours au stade des 6 leçons prototype)

### Conclusion étape 1
Le projet existe dans un état "brouillon avancé" avec une structure solide (6 blocs, 6 leçons, objectifs SMART, grille d'évaluation) mais manque encore de finalisation commerciale, de tests utilisateur et de quelques éléments clés (promesse définitive, gabarit de leçon, activités complètes). La cohérence interne est bonne — tous les éléments s'articulent autour du même objectif V1 pour le 18 janv. 2027.
