# Artefacts populaires pour le public cible, connexion et fonctionnement

## Public cible récapitulatif

D'après l'analyse des étapes 1 et 2, le public cible de XenoMind est :

1. **Créateurs de contenu et entrepreneurs numériques** — ont besoin de multiplier les sorties IA sans multiplier le temps
2. **Freelances et consultants** — facturent leurs heures d'IA aux clients, ont besoin de preuves de méthode
3. **Utilisateurs multi-IA quotidiens** — rencontrent le problème de perte de contexte entre changements d'IA

Pour chacun, certains artefacts sont plus populaires et plus utiles que d'autres. Voici ceux à privilégier pour V1.

---

## Artefacts populaires par segment

### 1. Créateurs de contenu et entrepreneurs numériques

| Artefact | Pourquoi populaire | Comment il fonctionne | Connexion avec le reste du dispositif |
|----------|-------------------|----------------------|--------------------------------------|
| **Calendar editorial structuré** | Planification de contenu multi-plateformes (blog, réseaux, newsletter) | Markdown + frontmatter dans GitHub, résumé dans Notion | Lié aux prompts de génération d'article, aux grilles d'évaluation de qualité |
| **Fiche de personnage/cible (buyer persona)** | Comprendre qui lit le contenu, adapter le ton | JSON structuré, versionné dans GitHub | Input des prompts de rédaction, croisé avec les résultats IA pour vérifier la pertinence |
| **Grille de scoring de contenu** | Objectif : publier moins, publier mieux | Grille 0-2 sur 6 critères (adaptée du dispositif XenoMind) | Reliée à l'activité HTML d'évaluation, stockée dans Notion avec statut |
| **Template de brief IA** | Standardiser les demandes aux différents modèles | Markdown avec frontmatter (rôle, tâche, contraintes, format) | Utilisé dans tous les workflows de production, cité dans les comparaisons multi-modèles |
| **Archives d'idées (backlog de contenu)** | Ne jamais manquer de sujets | Base Notion (tableau kanban) + export GitHub (markdown) | Synchronisé via Notion ↔ GitHub, source de vérité pour les prochains prompts |

### 2. Freelances et consultants

| Artefact | Pourquoi populaire | Comment il fonctionne | Connexion avec le reste du dispositif |
|----------|-------------------|----------------------|--------------------------------------|
| **Contrat de travail IA (SLA interne)** | Justifier les heures facturées, prouver la méthode au client | Document partagé dans Notion, versionné dans GitHub | Récupère les résultats des grilles d'évaluation comme preuve de qualité |
| **Fiche de projet client** | Cadrage rapide, suivi d'avancement | Page Notion (statut, priorité, date) + prompt GitHub associé | Le prompt structuré du projet est généré depuis la fiche Notion |
| **Feuille de temps IA** | Traçabilité des heures passées par modèle (facturation) | Tableau Notion + export CSV GitHub | Alimenté par les logs de session, relié aux factures émises |
| **Grille de vérification livrable** | Aucun zéro éliminatoire avant envoi au client | Grille 0-2 sur 6 critères, version freelance | Stockée dans Notion, liée au livrable GitHub |
| **Template de rapport de séance** | Ce qui a été fait, décisions, prochaines étapes | Markdown + frontmatter, généré par prompt IA | Archiver dans GitHub, résumé dans Notion |

### 3. Utilisateurs multi-IA quotidiens

| Artefact | Pourquoi populaire | Comment il fonctionne | Connexion avec le reste du dispositif |
|----------|-------------------|----------------------|--------------------------------------|
| **Matrice modèle → tâche** | Savoir quel IA utiliser pour quel type de tâche | Tableau simple (Notion + GitHub markdown) | Référencé dans chaque workflow, mis à jour avec l'expérience |
| **Historique de contexte (mémoire partagée)** | Ne plus réexpliquer le projet à chaque changement d'IA | Stocké double : Notion (mémoire vivante) + GitHub (versioning) | Le cœur du dispositif XenoMind — l'artefact central |
| **Grille de détection de biais** | Identifier quand une IA sort de son rôle | Checklist intégrée aux activités HTML | Utilisée après chaque réponse IA importante |
| **Fiche de gestes anti-biais** | Actions concrètes pour corriger les biais détectés | Markdown, un par biais (6 fiches) | Liées aux leçons, appliquées dans les activités |
| **Export de session (JSON)** | Sauvegarder l'état d'une conversation pour reprise ultérieure | Généré manuellement ou via script | Stocké dans GitHub, importable dans Notion pour suivi |

---

## Comment les artefacts se connectent entre eux

### Flux de connexion général

```
┌─────────────────────────────────────────────────────────────┐
│                   NOTION (Mémoire vivante)                   │
│  Pages projet | Propriétés | Vues | Wikilinks | Suivi        │
└─────────────────────────────────────────────────────────────┘
                            ↕ (liens croisés)
┌─────────────────────────────────────────────────────────────┐
│                   GITHUB (Versioning & Code)                 │
│  Prompts markdown | Code | HTML activités | Grilles JSON     │
└─────────────────────────────────────────────────────────────┘
                            ↕ (exports/imports)
┌─────────────────────────────────────────────────────────────┐
│          IA (ChatGPT, Claude, Gemini — production)           │
│  Prompts → Sorties → Comparaisons → Grilles d'évaluation     │
└─────────────────────────────────────────────────────────────┘
                            ↕ (activités)
┌─────────────────────────────────────────────────────────────┐
│      ACTIVITÉS HTML interactives (apprentissage pratique)    │
│  Vanilla JS, aucun framework, testées desktop + mobile      │
└─────────────────────────────────────────────────────────────┘
```

### Exemple de chaîne de connexion complète : création d'un article de blog

1. **Notion** : Page de projet "Article X" créée avec propriétés (statut=brouillon, cible=entrepreneurs numériques, date=2027-01-15)
2. **GitHub** : Prompt structuré créé `prompts/blog/article-x.md` avec frontmatter (modèle=claude, biais=ancrage, version=v0.1)
3. **IA** : Prompt exécuté avec Claude → sortie générée → sauvegardée dans `outputs/blog/article-x.md`
4. **HTML** : Activité d'évaluation créée `activities/eval-article-x.html` — grille 0-2 sur 6 critères
5. **Notion** : Résumé de l'article créé, lien vers le prompt GitHub, lien vers l'activité HTML, score enregistré
6. **GitHub** : Article final versionné, PR ouverte pour relecture, merge après validation

### Conventions de nommage pour faciliter la connexion

| Type de fichier | Préfixe | Exemple | Stockage principal |
|-----------------|---------|---------|-------------------|
| Prompt structuré | `prompt-` | `prompt-blog-article-x.md` | GitHub |
| Sortie IA | `output-` | `output-claude-blog-x.md` | GitHub |
| Comparaison multi-modèle | `comp-` | `comp-blog-x.json` | GitHub |
| Activité HTML | `activity-` | `activity-eval-blog-x.html` | GitHub + Notion (lien) |
| Grille d'évaluation | `eval-` | `eval-blog-x.md` | GitHub + Notion (propriété) |
| Page de projet Notion | (automatique) | (titre dans Notion) | Notion |
| Feuille de temps | `timesheet-` | `timesheet-jan-2027.csv` | GitHub + Notion |
| Rapport de séance | `report-` | `report-2026-12-28.md` | GitHub + Notion |

---

## Avantages de ce modèle d'artefacts

1. **Pas de verrouillage** : Tout est en markdown/JSON/HTML — lisible par n'importe quel outil
2. **Double exemplaire** : Notion pour le suivi, GitHub pour l'historique — si l'un meurt, l'autre survit
3. **Reproductible** : Chaque artefact est généré par un prompt structuré, réutilisable sur un nouveau projet
4. **Traçable** : Git history permet de voir qui a fait quoi, quand, et pourquoi
5. **Évaluable** : La grille d'évaluation intégrée permet de mesurer la qualité de chaque artefact avant livraison

---

## Prochaine étape pour cet artefact

Dans le cadre de l'enrichissement de l'ebook, ces artefacts doivent être :
1. **Documentés** avec gabarits réutilisables (fichiers .md prêts à copier)
2. **Connectés** aux leçons existantes (chaque leçon produit un ou plusieurs artefacts)
3. **Validés** avec la grille 0-2 sur 6 critères
4. **Synchronisés** Notion ↔ GitHub selon les conventions ci-dessus

---
*Suite : voir `14_gestion-projet-llm-pilote.md` pour la gestion de projet dans un contexte LLM-piloté.*