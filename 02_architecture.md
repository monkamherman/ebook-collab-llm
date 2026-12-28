# Architecture du projet : Notion + GitHub + Artifacts

## Mémoire partagé : Notion

**Rôle :** Base de connaissances centrale, prise de décision, suivi d'avancement.

- **Pages de projet** : structure hiérarchique (projet > sections > leçons > activités)
- **Grille d'évaluation** : critères de réussite, statut des artefacts
- **Historique** : journal des décisions, dates, responsables
- **Avantages** : rich text, wikilinks, propriétés, vue tableau/calendrier
- **Limites** : pas de versioning natif, nécessite export pour sauvegarde

## Contrôle de version : GitHub

**Rôle :** Code, prompts, scripts, artefacts finaux, historique complet.

- **Dépôt principal** : structure du projet, gabarits, scripts de génération
- **Issues** : suivi des bugs, améliorations, idées
- **Pull Requests** : relecture collaborative des prompts, des grilles, des activités
- **Actions (CI/CD)** : génération automatique de l'ebook HTML, tests de validation
- **Avantages** : versioning complet, historique, collaboration via PR, deployment automatique
- **Limites** : pas de rich text natif, nécessite markdown

## Artifacts : sorties créatives

**Rôle :** Livrables tangibles, code, conceptions, outputs des activités.

- **Définition** : tout ce qui sort d'une séance de travail avec les LLM
  - Prompts structurés
  - Code généré
  - Conceptions d'architecture
  - Rapports d'essai
  - Fiches d'activité
- **Stockage** : 
  - Dans le projet GitHub (code, markdown)
  - Dans Notion (rich text, liens, propriétés)
  - Fichiers locaux HTML pour les activités interactives
- **Flux de travail** : création → validation → export → intégration dans le mémoire

## Schéma global du dispositif

```
Notion (mémoire)                GitHub (versioning)
       ↑                                   ↑
   / \                                 / \
  /   \                               /   \
 projets  études de cas             prompts   scripts
  |     |                             |     |
  ↓     ↓                             ↓     ↓
Activités HTML                    Livrables finaux
       \                               /
        \_____________________________/
                 Artefacts (partagés)
```

## Flux de travail typique

1. **Démarrage** : Cadrage dans Notion (objectif, critères, échéance)
2. **Répartition** : Qui utilise quel modèle pour quel type de tâche
3. **Production** : Création de contenu (prompts, code, analyses) avec les LLM
4. **Artifact** : Sortie enregistrée dans GitHub (markdown/code) et résumée dans Notion
5. **Validation** : Revue par l'équipe, grille d'évaluation
6. **Itération** : Ajustements, nouveaux prompts, nouvelles activités HTML
7. **Export** : Génération de l'ebook (HTML + markdown) à partir des deux sources

## Personnes-clés et rôles (exemple)

| Rôle | Responsabilité | Outils |
|------|---------------|--------|
| **Chef de projet** | Cadrage, coordination, validation finale | Notion, GitHub Issues |
| **Développeur/Assistants IA** | Création de prompts, code, analyses | ChatGPT/Claude/Gemini, GitHub |
| **Révisseur** | Qualité, cohérence, formatage | Notion, GitHub PR |
| **Testeur** | Validation des activités HTML, UX | Navigateur, devices réels |
