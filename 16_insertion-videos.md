# Réflexion sur l'insertion de vidéos pour mieux expliquer certains aspects

## Pourquoi des vidéos ?

L'activité interactive HTML (activité-1.html) est un bon point de départ, mais certaines leçons nécessitent une **explication visuelle** que du texte seul ne peut transmettre efficacement :

### Cas où les vidéos seraient utiles

| Leçon / Aspect | Problème qu'une vidéo résout | Exemple concret |
|---------------|------------------------------|----------------|
| **Biais cognitifs complexes** (automation bias, confirmation bias) | Les concepts abstraits sont difficiles à visualiser | Animer la différence entre "plausibilité" et "preuve" avec des exemples concrets |
| **Workflow multi-IA** | Montrer le flux de collaboration sans écrire 10 pages | Vidéo courte montrant ChatGPT → Claude → Gemini → synthèse finale |
| **Activités interactives** | L'utilisateur a besoin de voir ce qu'il va faire avant de cliquer | Démonstration pas-à-passage de l'activité 1.1.2 |
| **Objectif SMART V1** | Rendre l'échéance lointaine plus tangible | Timeline animée vers le 18 janvier 2027 |
| **Gestes anti-biais** | Visualiser le processus de correction | Schéma animé : "Option A → Bias détecté → Option C → Justification" |

### Contraintes techniques

- **Pas de TTS ElevenLabs installé** (`sag` échoué — champ `text` manquant). Alternative : utiliser `message` tool ou générer audio via un autre provider.
- **Pas de vidéo native dans le format ebook** — le format hybride "cœur du dispositif" (Markdown + HTML interactif) doit rester dominant. Les vidéos peuvent être :
  - **Complémentaires** (vidéo optionnelle, payante ou freemium)
  - **Intégrées dans l'activité HTML** comme embed (si support natif disponible)
  - **Partie V2** (formation avancée, pas V1)

### Proposition concrète

Pour l'activité 1.1.2 ("Décider un ou plusieurs"), ajouter une section vidéo de 90 secondes :
1. Présenter les 3 options (A: automatisation totale, B: mixte, C: sans automatisation)
2. Montrer le biais d'automatization bias en action
3. Montrer comment réinverser l'ordre après décision
4. **Clé :** Le lien vers cette vidéo est inclus dans la grille d'auto-évaluation

### Alternatives sans vidéo

Si aucune vidéo n'est disponible :
- **Animation CSS/JS** simple dans l'activité HTML (pas de framework)
- **Schémas animés** (SVG) pour les architectures Notion ↔ GitHub
- **GIFs** courts pour montrer des transitions (prompts → sorties → comparaison)

---

## Priorité pour V1 vs V2

| Niveau | V1 | V2 |
|--------|----|----|
| Vidéo intégrée dans activité | ❌ Non prévue | ✅ Possible (option premium) |
| Vidéo comme contenu supplémentaire | ❌ Non | ✅ Oui (complémentaire) |
| Vidéo dans le format ebook principal | ❌ Non | ✅ Oui (section "Formats V2") |

**Recommandation :** Ne pas surcharger V1 avec des vidéos. Introduire les vidéos progressivement dans V2 comme option premium ou comme extension des activités existantes.

---

## Mise en œuvre rapide (V1)

Si on veut commencer vite sans vidéo :

1. **Activité-1.html** existe déjà — ajouter un bouton "Voir la démonstration" qui ouvre une page vidéo externe (YouTube, Vimeo, etc.)
2. **Grille d'auto-évaluation** inclut une case "Vidéo vérifiée ?" avec lien
3. **FAQ** répond à la question "Comment ça marche exactement ?"

---

## Conclusion

Les vidéos sont un excellent moyen de rendre abstrait concret, surtout pour les concepts de biais et de workflow multi-IA. Mais pour V1, le format hybride (Markdown + HTML interactif) suffit. Pour V2, les vidéos deviennent un atout différenciant si le budget le permet.

**Prochaine étape :** Créer le fichier `16_insertion-videos.md` (ici) et décider si on intègre les vidéos dans l'activité-1.html ou les garde pour V2.

---
*Ce document complète l'enrichissement de l'ebook-collab-llm avec :*
- `13_artefacts-populaires.md` — utilisation des artefacts populaires par segment cible
- `14_gestion-projet-llm-pilote.md` — gestion de projet dans un contexte LLM-piloté
- `15_perspective-automatisation.md` — perspectives de la formation vers l'automatisation
- `16_insertion-videos.md` — réflexion sur l'insertion de vidéos
