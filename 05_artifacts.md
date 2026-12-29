# Utilisation des artefacts : Notion, GitHub, et sorties créatives

## Qu'est-ce qu'un "artéfact" dans ce contexte ?

Tout sortie tangible issue d'un travail collaboratif avec des LLM :

- **Prompts structurés** : la recette complète (rôle, tâche, contraintes, format)
- **Code généré** : fonctions, scripts, extraits, prototypes
- **Analyses et rapports** : résumés, grilles d'évaluation, bilans
- **Activités interactives** : fichiers HTML avec leurs dépendances minimales
- **Conceptions et schémas** : architectures, workflows, cartes mentales
- **Fiches d'exercice** : gabarits, grilles d'auto-évaluation, QCM
- **Rapports de séance** : ce qui a été fait, les décisions, les prochaines étapes

## Stockage et flux : Notion ↔ GitHub

### Notion : mémoire vivante, rich text, propriétés

**Où stocker :**
- Pages de projet (structure, cadrage, grille d'évaluation)
- Résumés de leçons (apercu rapide, état d'avancement)
- Journal d'expérimentation (chronologie, décisions)
- Fiches de rôle IA (forces, limites, usages conseillés)
- Grilles d'auto-évaluation (remplies à chaud)
- Liens vers les artefacts GitHub

**Avantages :**
- Rich text avec mise en forme
- Propriétés personnalisées (statut, priorité, responsable, date)
- Vues multiples (tableau, calendrier, liste)
- Wikilinks entre pages
- Partage facile (liens, exports)

**Limites :**
- Pas de versioning natif (historique basique seulement)
- Difficile de diff/merge sur du contenu rich text
- Pas de collaboration via PR/pull-request
- Exports limités (markdown basique, pas de code préservé à 100%)

### GitHub : versioning, code, collaboration

**Où stocker :**
- Prompts structurés (fichiers markdown avec frontmatter)
- Code source (scripts, générateurs, outils)
- Fichiers HTML d'activités (avec ressources associées)
- Grilles d'évaluation (markdown, CSV, JSON)
- Journal d'expérimentation (fichiers de log)
- Artefacts finaux (PDF, exports, bundles)
- Documentation et gabarits

**Avantages :**
- Versioning complet (git history)
- Collaboration via Pull Requests
- Review et discussion sur chaque changement
- CI/CD possible (génération automatique, tests)
- Branching pour expérimentation
- GitHub Pages pour publication

**Limites :**
- Markdown seulement (pas de rich text avancé)
- Pas de propriétés personnalisées natives (nécessite frontmatter)
- Interface moins adaptée aux résumés narratifs longs
- Nécessite des conventions de nommage pour l'organisation

## Flux de travail Artefacts : du dépôt à la mémoire

```
Création ──► GitHub (markdown/code) ──► Export ──► Notion (résumé)
     ↓                                      ↓
  Prompt ──► Test ──► Ajustement           ↑────────────────┘
     │                                          ↑
     └─────── Documentation ──────────────────┘
```

### Exemple de flux complet : création d'une leçon

1. **Prompt initial** :
   - Créé avec Claude (rédaction excellente)
   - Stocké dans `github/prompts/01-01-2-1.md`
   - Frontmatter : biais, objectif, modèle, date, version

2. **Test et génération** :
   - Exécuté avec ChatGPT et Gemini aussi
   - Sorties comparées dans `github/comparisons/01-01-2-1.json`
   - Greste anti-biais notés

3. **Export Notion** :
   - Résumé de la leçon créé dans Notion
   - Propriétés : statut= brouillon, biais= ancrage, version= v0.1
   - Link vers le prompt GitHub : `[[github/prompts/01-01-2-1]]`
   - Link vers les comparaisons : `[[github/comparisons/01-01-2-1]]`

4. **Activité HTML** :
   - Fichier créé : `activities/01-01-2-1.html`
   - Dependencies : aucun (vanilla JS, pas de framework)
   - Testé sur desktop/mobile
   - GitHub : `activities/01-01-2-1.html`
   - Notion : lien vers l'activité

5. **Grille d'auto-évaluation** :
   - Remplie par l'utilisateur après avoir fait l'activité
   - GitHub : `activities/01-01-2-1/evaluation.md`
   - Notion : propriété de la leçon (score, commentaires)

6. **Validation** :
   - Grille 0-2 sur 6 critères → score ≥ 9 requis
   - Aucun zéro éliminatoire validé par humain
   - Si OK → statut Notion = "validé", si non → itération

## Gabarits d'artéfact

### 1. Prompt structuré (markdown + frontmatter)

```markdown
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

### 2. grille d'auto-évaluation (markdown)

```markdown
# Grille d'auto-évaluation : activité 01-01-2-1

**Avez-vous complété toutes les étapes de l'activité avant d'évaluer ?** [ ] Oui [ ] Non

| Critère | Score (0-2) | Commentaire |
|---------|-------------|-------------|
| Complétude | | Toutes les sous-tâches ont été réalisées ? |
| Précision | | Les réponses sont-elles exactes et bien étayées ? |
| Cohérence interne | | Le raisonnement tient-il de bout en bout ? |
| Utilisabilité | | L'activité est-elle claire à suivre ? |
| Couverture des biais | | Les biais ciblés ont-ils été abordés ? |
| Valeur pédagogique | | Avez-vous appris quelque chose de nouveau ? |

**Score total :** ___ / 12

**Validation :** score ≥ 9 requis pour validation. ___ / 12 atteint [ ] Oui [ ] Non

**Commentaires généraux :**
```

### 3. fichier HTML d'activité (skeleton)

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Activité 1.1.2 : Décider un ou plusieurs</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 800px; margin: 2rem auto; padding: 1rem; }
    .step { margin-bottom: 1.5rem; padding: 1rem; border: 1px solid #e0e0e0; border-radius: 4px; }
    .button { padding: 0.5rem 1rem; background: #3b82f6; color: white; border: none; border-radius: 4px; cursor: pointer; }
    .button:disabled { background: #9ca3af; cursor: not-allowed; }
  </style>
</head>
<body>
  <h1>Activité 1.1.2 : Décider un ou plusieurs</h1>
  
  <div class="step">
    <h3>Contexte</h3>
    <p>Vous êtes l'équipe produit de X. Vous devez décider quelles fonctionnalités développer en priorité.</p>
  </div>
  
  <div class="step">
    <h3>Votre décision</h3>
    <label for="option">Choisissez votre option prioritaire :</label>
    <select id="option">
      <option value="a">Option A : Automatisation totale</option>
      <option value="b">Option B : Mixte humain+IA</option>
      <option value="c">Option C : Sans automatisation</option>
    </select>
  </div>
  
  <div class="step">
    <h3>Justification</h3>
    <textarea id="justification" rows="3" placeholder="Expliquez pourquoi vous avez choisi cette option en tenant compte des biais..."></textarea>
  </div>
  
  <button class="button" id="validate" disabled>Valider</button>
  
  <script>
    // Logique interactive basique
    const select = document.getElementById('option');
    const textarea = document.getElementById('justification');
    const button = document.getElementById('validate');
    
    select.addEventListener('change', () => {
      button.disabled = !select.value || !textarea.value.trim();
    });
    
    textarea.addEventListener('input', () => {
      button.disabled = !select.value || !textarea.value.trim();
    });
  </script>
</body>
</html>
```

## Synchronisation Notion ↔ GitHub : conventions

### Pour chaque leçon/activité, les métadonnées doivent exister dans les deux endroits :

| Champ | Notion | GitHub (frontmatter) |
|-------|---------|---------------------|
| **Titre** | Titre de la page | `title` |
| **Biais** | Propriété "Biais" | `biases` array |
| **Modèle** | Propriété "Modèle" | `model` |
| **Version** | Propriété "Version" | `version` |
| **Statut** | Propriété "Statut" | `status` |
| **Date** | Propriété "Date" | `date` |
| **Lien croisé** | Wikilink `[[github/...]]` | `notion_link` field (custom) |
| **Score évaluation** | Propriété "Score" | `evaluation.score` |
| **Commentaires** | Zone de texte | `evaluation.comments` |

### Commandes de synchronisation (scripts suggérés)

```bash
# Exporter une page Notion vers markdown GitHub
ntn pages get PAGE_ID --export > github/content/leçon-XX.md

# Mettre à jour le statut depuis GitHub
# Modifier le frontmatter, puis :
ntn pages update PAGE_ID --content "$(cat github/content/leçon-XX.md)"

# Synchroniser les évaluations
# GitHub : evaluation.json → Notion propriété correspondante
```

## Bonnes pratiques

1. **Toujours stocker le "source of truth" dans GitHub** (versioning, historique, collaboration)
2. **Utiliser Notion comme interface de lecture et suivi** (rich text, propriétés, vues)
3. **Maintenir les liens croisés** (toujours ajouter les wikilinks entre les deux)
4. **Versionner les prompts** (tout changement de prompt = nouvelle version dans GitHub)
5. **Documenter les artefacts** (tout fichier HTML/JS doit avoir un README dans son dossier)
6. **Faire des exports réguliers** (pas attendre la fin du projet pour exporter de Notion)
7. **Utiliser les propriétés Notion pour le suivi** (statut, priorité, responsable, date)
8. **Garder les HTML d'activités indépendants** (pas de dépendances lourdes, pas de build step complexe)

## Prochaine étape immédiate

Dans le cadre de cet ebook, l'action prioritaire est de :

1. **Créer la première leçon** (Bloc A : réécrire l'objectif SMART)
2. **Documenter le prompt** associé dans GitHub avec le prompt structuré
3. **Tester le prompt** avec au moins deux modèles (ChatGPT + Claude)
4. **Créer l'activité HTML correspondante**
5. **Remplir la grille d'auto-évaluation** après test
6. **Mettre à jour Notion** avec le résumé, le statut, les liens GitHub

Cela ouvre la première section de l'ebook et établit le modèle reproductible pour toutes les leçons suivantes.
