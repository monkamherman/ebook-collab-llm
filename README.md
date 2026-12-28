# Ebook : Collaboration entre plusieurs LLM

## Un guide pratique pour les projets d'équipe avec assistants IA

### Présentation

Cet ebook est un guide divisé en deux parties complémentaires :

1. **La partie présentation** : architecture, workflows, grilles d'évaluation, concepts clés pour organiser la collaboration entre plusieurs LLM (ChatGPT, Claude, Gemini, etc.)

2. **La partie interactive** : activités pratiques en HTML à réaliser soi-même, avec des prompts structurés, des grilles d'auto-évaluation et des exercices concrets.

**Objectif :** À la fin, tu seras capable de structurer un projet multi-LLM, d'utiliser Notion comme mémoire partagée et GitHub pour le versioning, de créer des artifacts interactifs, et d'évaluer la qualité collaborative.

**Outils principaux :**
- **Notion** : mémoire partagé, grille d'évaluation, suivi de projet
- **GitHub** : versioning, prompts, code, artefacts, collaboration via PR
- **LLM** : ChatGPT, Claude, Gemini (et autres selon disponibilité)
- **HTML/CSS/JS** : activités interactives (vanilla, pas de framework lourd)

**Échéance visuelle :** Version V1 complète d'ici le **18 janvier 2027**.

### Structure du projet

```
ebook-collab-llm/
├── 00_cover.md          # Page de couverture
├── 01_intro.md          # Introduction : pourquoi collaborer avec plusieurs LLM ?
├── 02_architecture.md   # Architecture du projet : Notion + GitHub + Artifacts
├── 03_workflows.md      # Workflows de collaboration multi-LLM + leçons prototype
├── 04_activities/       # Activités interactives (HTML) - DOSSIER
│   └── activity-1.html  # Première activité (leçon 1.1.2 : décision + biais)
├── 05_artifacts.md      # Utilisation des artefacts : Notion, GitHub, sorties créatives
├── 06_conclusion.md     # Conclusion : bilan et perspectives
├── 07_audit-etat.md     # Audit de l'état du projet XenoMind
├── 08_public-cible.md   # Analyse du public cible
├── 09_usages-reels.md   # Usages réels et problèmes du marché
├── 10_concurrents.md    # Produits concurrents et alternatives
├── 11_format-utilisation.md # Évaluation des formats pédagogiques
├── 12_commercialisation.md  # Étude de commercialisation (Étape 6)
├── 13_artefacts-populaires.md # Artefacts populaires par segment cible
├── 14_gestion-projet-llm-pilote.md # Gestion de projet LLM-piloté
├── 15_perspective-automatisation.md # Perspectives vers l'automatisation
├── 16_insertion-videos.md # Réflexion sur l'insertion de vidéos
└── README.md            # Présentation de l'ebook (cet fichier)
```

### État actuel

- ✅ **00_cover.md** — Page de couverture créée
- ✅ **01_intro.md** — Introduction créée
- ✅ **02_architecture.md** — Architecture Notion/GitHub/Artifacts créée
- ✅ **03_workflows.md** — 5 workflows + leçons prototype (incl. leçon 1.1.2) créées
- ✅ **04_activities/activity-1.html** — Première activité HTML interactive créée
- ✅ **05_artifacts.md** — Détail des artefacts, stockage Notion↔GitHub, gabarits créés
- ✅ **06_conclusion.md** — Conclusion et perspectives créée
- ✅ **07_audit-etat.md** — Audit de l'état du projet créé
- ✅ **08_public-cible.md** — Analyse du public cible créée
- ✅ **09_usages-reels.md** — Usages réels et problèmes du marché créée
- ✅ **10_concurrents.md** — Analyse concurrents créée
- ✅ **11_format-utilisation.md** — Évaluation des formats créée
- ✅ **12_commercialisation.md** — Étude de commercialisation créée
- ✅ **13_artefacts-populaires.md** — Artefacts populaires par segment créée
- ✅ **14_gestion-projet-llm-pilote.md** — Gestion de projet LLM-piloté créée
- ✅ **15_perspective-automatisation.md** — Perspectives d'automatisation créée
- ✅ **16_insertion-videos.md** — Réflexion insertion vidéos créée
- ✅ **README.md** — Présentation mise à jour
- ⏳ **Version V1** — Objectif : 18 janvier 2027

### Workflows principaux (apercu)

1. **Cadrage initial** (Séance 1) : Objectif SMART, critères, structure, rôles
2. **Production de leçons** : Prompts structurés, répartition des modèles, génération, gestes anti-biais, validation rapide
3. **Création d'activités HTML** : Scénario, code HTML, test, documentation
4. **Validation et itération** : Grille 0-2 sur 6 critères, score ≥ 9 requis, zéro éliminatoire humain
5. **Export et publication** : Génération ebook HTML+Markdown, déploiement, bilan

### Première leçon : 1.1.2 — Décider un ou plusieurs

**Biais ciblés :** Automation bias + Anchoring bias

**Geste anti-biais :** Avant de prendre une décision, lister explicitement les trois options alternatives non présentées en premier, et documenter les raisons pour lesquelles chaque option pourrait être sous-optimal. Après avoir pris une décision, réévaluer en inversant l'ordre des options.

**Prompt structuré :** Voir fichier `03_workflows.md` (section "Leçon 1.1.2")

**Activité interactive :** `04_activities/activity-1.html`
- L'utilisateur choisit parmi 3 options (automatisation totale, mixte, sans automatisation)
- Doit justifier son choix en tenant compte des biais
- Doit identifier quel biais il risque de rencontrer
- Bouton "Valider et continuer" qui mène à la prochaine étape

**Grille d'auto-évaluation :** Voir `03_workflows.md` (section "Grille d'auto-évaluation : leçon 1.1.2")

### Comment démarrer

Pour commencer immédiatement :

1. **Lire la structure** (00_cover.md → 01_intro.md → 02_architecture.md)
2. **Comprendre le workflow 1** (03_workflows.md, section "Cadrage initial")
3. **Cadrer le Bloc A** : objectif SMART, promesse commerciale, brief XENOPS 1 page, gabarit de leçon (dans Notion)
4. **Passer à la leçon 1.1.2** : lire le contenu, puis réaliser l'activité HTML `04_activities/activity-1.html`
5. **Remplir la grille d'auto-évaluation** après l'activité
6. **Mettre à jour Notion** avec le résumé, le statut, les liens GitHub

### Perspectives

Au-delà du 18 janvier 2027, l'ebook pourra être enrichi avec :
- Nouvelles leçons et nouveaux biais
- Plus d'activités HTML interactives
- Études de cas supplémentaires
- Framework générique pour tout projet collaboratif IA
- Version "légère" pour des projets plus courts

---

**Prochaine étape immédiate :** Commencer le **Bloc A** (cadrage final) dans Notion, puis passer à la **leçon 1.1.2** et réaliser l'activité HTML correspondante.
