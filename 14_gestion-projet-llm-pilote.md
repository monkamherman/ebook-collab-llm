# Gestion de projet dans un contexte LLM-piloté

## Qu'est-ce qu'un projet LLM-piloté ?

Un projet LLM-piloté est un projet dont une partie substantielle de la production (rédaction, code, analyse, conception) est générée par des assistants IA (ChatGPT, Claude, Gemini, etc.), sous la direction d'un humain qui garde le contrôle de la cadrage, de la validation et de la publication.

Contrairement à un projet classique où l'humain exécute chaque tâche, dans un projet LLM-piloté l'humain devient **chef d'orchestre** : il définit l'objectif, répartit les rôles entre les modèles, vérifie les sorties, itère et publie.

---

## Les 5 phases d'un projet LLM-piloté

### Phase 1 : Cadrage initial (Bloc A)

L'objectif SMART est défini avant toute production IA. Sans ce cadre, le projet dérive et les modèles produisent de la "plausibilité" sans preuve.

**Livrables du cadrage :**
- Objectif SMART clair (spécifique, mesurable, atteignable, réaliste, temporel)
- Critères de réussite (ce qui signifie "projet terminé avec succès")
- Rôles assignés (quel humain, quel modèle pour quel type de tâche)
- Échéance et jalons
- Matrice modèle → tâche (qui fait quoi)

**Artefacts produits :**
- `00_objectif-smart.md` (GitHub + Notion)
- `01_matrice-modele-tache.md` (GitHub + Notion)
- Page de projet Notion avec propriétés (statut, priorité, échéance)

### Phase 2 : Production assistée par LLM

Les assistants génèrent le contenu selon les prompts structurés. Plusieurs modèles peuvent être sollicités pour comparer les sorties.

**Règles de production :**
- Chaque prompt doit avoir un frontmatter (rôle, tâche, contraintes, format, modèle cible, date, version)
- Pas de génération sans objectif clair (pas de "écris quelque chose sur X")
- Plusieurs modèles testés pour les tâches critiques (comparaison obligatoire si le résultat est stratégique)
- Chaque sortie est immédiatement évaluée avec la grille 0-2 sur 6 critères

**Artefacts produits :**
- `prompts/*.md` — prompts structurés versionnés
- `outputs/*.md` — sorties brutes des modèles
- `comparisons/*.json` — comparaisons multi-modèles
- Grilles d'évaluation remplies pour chaque sortie

### Phase 3 : Validation et itération

La grille d'évaluation 0-2 sur 6 critères est appliquée. Score ≥ 9 requis. Aucun zéro éliminatoire en vérification humaine.

**Si score < 9 :**
- Le prompt est ajusté (nouvelle version dans GitHub)
- Le modèle est changé si nécessaire
- L'itération est documentée (pourquoi le premier essai a échoué, quel ajustement)

**Si score ≥ 9 :**
- La sortie est marquée "validée" dans Notion
- Le lien vers l'artefact GitHub est ajouté à la page Notion
- Le projet avance à la tâche suivante

### Phase 4 : Création d'activités et d'artefacts interactifs

Les leçons et exercices sont transformés en activités HTML interactives (vanilla JS, aucun framework lourd) pour l'apprentissage pratique.

**Artefacts produits :**
- `activities/*.html` — activités interactives
- `activities/*.md` — documentation de chaque activité
- Grilles d'auto-évaluation associées

### Phase 5 : Export et publication

L'ebook final (PDF consolidé + activités HTML) est généré à partir des deux sources (Notion + GitHub).

**Artefacts produits :**
- PDF consolidé (tous les fichiers Markdown)
- Activités HTML packagées
- Page de vente (Gumroad / Chariow / etc.)
- Objectif SMART V1 validé (échéance 18 janvier 2027)

---

## Rôles et responsabilités dans l'équipe LLM

| Rôle | Responsabilité | Outils principaux |
|------|---------------|------------------|
| **Chef de projet humain** | Cadrage, définition de l'objectif, répartition des rôles, validation finale | Notion, GitHub Issues, grille d'évaluation |
| **Assistant IA (producteur)** | Génération de contenu selon prompts structurés | ChatGPT, Claude, Gemini |
| **Assistant IA (vérificateur)** | Comparaison des sorties, détection de biais, proposition d'ajustements | Autre modèle que le producteur |
| **Révisseur humain** | Relecture, contrôle qualité, application de la grille d'évaluation | Notion, GitHub PR |
| **Testeur UX** | Validation des activités HTML, expérience utilisateur | Navigateur, devices réels |

---

## Matrice modèle → tâche recommandée

| Type de tâche | Modèle recommandé | Pourquoi |
|--------------|------------------|----------|
| Rédaction créative, storytelling | Claude | Bonne maîtrise du français, style naturel, longues fenêtres de contexte |
| Raisonnement complexe, code, analyse | ChatGPT | Forte capacité de raisonnement étape-par-étape, bon pour le code |
| Multimodal, résumé de documents longs, recherche | Gemini | Grande fenêtre de contexte, capacités multimodal |
| Prompts structurés, JSON, format strict | ChatGPT ou Claude | Respect des contraintes de format |
| Comparaison de sorties | Deux modèles différents | Éviter le biais d'un seul modèle |

---

## Flux de synchronisation Notion ↔ GitHub pour la gestion de projet

```
┌─────────────────────────────────────────────────────────────┐
│                   PHASE 1 : CADRAGE                         │
│  Notion : Page projet (statut, priorité, échéance)          │
│  GitHub : objectif-smart.md, matrice-modele-tache.md        │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   PHASE 2 : PRODUCTION                      │
│  Prompts structurés → GitHub                                │
│  Sorties IA → GitHub (outputs/)                             │
│  Comparaisons → GitHub (comparisons/)                       │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   PHASE 3 : VALIDATION                      │
│  Grille d'évaluation → GitHub (evals/)                      │
│  Statut "validé" → Notion (propriété)                       │
│  Lien croisé GitHub ↔ Notion                                │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   PHASE 4 : ACTIVITÉS                       │
│  HTML interactif → GitHub (activities/)                     │
│  Documentation → Notion + GitHub                            │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   PHASE 5 : PUBLICATION                     │
│  PDF consolidé → Gumroad/Chariow                            │
│  Objectif V1 atteint → Notion (statut = terminé)            │
└─────────────────────────────────────────────────────────────┘
```

---

## Conventions pour la gestion de projet LLM-piloté

### 1. Frontmatter obligatoire pour chaque prompt

```markdown
---
title: "Prompt de production : article de blog X"
model: "claude-3-5-sonnet"
date: "2026-12-28"
version: "0.1"
status: "draft"
biases_targeted: ["ancrage", "automation"]
task_type: "redaction"
---

## Rôle
Tu es un rédacteur spécialisé en contenu pour entrepreneurs numériques.

## Tâche
...

## Contraintes
...

## Format de sortie
...
```

### 2. Propriétés Notion obligatoires pour chaque page de projet

| Propriété | Type | Exemple |
|-----------|------|---------|
| Statut | Select | brouillon / en-cours / validé / publié |
| Priorité | Select | haute / moyenne / basse |
| Échéance | Date | 2027-01-18 |
| Modèle principal | Select | claude / chatgpt / gemini / mixte |
| Biais ciblés | Multi-select | ancrage / automation / confirmation |
| Score évaluation | Number | 0-12 |
| Lien GitHub | URL | https://github.com/... |

### 3. Workflow de validation (checklist)

- [ ] Objectif SMART défini (Bloc A coché)
- [ ] Prompt structuré créé avec frontmatter
- [ ] Prompt testé avec au moins deux modèles (si tâche critique)
- [ ] Sortie évaluée avec grille 0-2 sur 6 critères
- [ ] Score ≥ 9 atteint
- [ ] Vérification humaine (aucun zéro éliminatoire) validée
- [ ] Statut Notion mis à jour = "validé"
- [ ] Lien GitHub ajouté à la page Notion
- [ ] Activité HTML créée (si applicable)
- [ ] Documentation mise à jour

---

## Prochaine étape pour cet artefact

Dans l'enrichissement de l'ebook, ce chapitre doit :
1. **Donner des templates prêts à l'emploi** pour le cadrage, les prompts, les grilles
2. **Montrer des exemples concrets** de projets LLM-pilotés (cas d'usage réels)
3. **Prévoir une section "Démarrage rapide"** pour qu'un utilisateur puisse lancer son premier projet LLM-piloté en moins d'une heure

---
*Suite : voir `15_perspective-automatisation.md` pour les perspectives d'automatisation de la formation.*