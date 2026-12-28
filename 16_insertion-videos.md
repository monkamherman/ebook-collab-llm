# Insertion de vidéos — analyse confrontée à la structure réelle du livrable

## Rappel de la structure réelle (dépôt `monkamherman/xenomind`)

Le prototype de formation est :
- **Un fichier HTML unique autonome** (`index.html`, ~101 Ko) — aucun serveur, aucun compte, aucune dépendance
- **Utilisable hors ligne**, y compris sur Android — le README le promet explicitement
- **Aucune requête réseau** à l'usage
- Leçons stockées en JSON (`content/lessons/*.json`) et **incorporées dans `index.html` par un générateur**
- Progression en **localStorage** du navigateur, avec états distincts : réponse enregistrée / auto-vérification / validation explicite de leçon
- Leçons suivantes **verrouillées** tant que la leçon en cours n'est pas validée
- Contenu fictif XENOPS étiqueté comme démonstratif

Ces constantes changent radicalement l'analyse des vidéos par rapport à la première hypothèse.

---

## Ce que la structure impose

| Constante du livrable | Conséquence sur une vidéo classique |
|---|---|
| Hors ligne, aucune requête réseau | Un embed YouTube/Vimeo **casse la promesse** — la leçon ne marche plus sans internet |
| Fichier unique à transférer sur mobile | Une vidéo MP4 embarquée (base64) fait passer le fichier de ~100 Ko à **plusieurs Mo** — transfert Android pénalisé, et localStorage n'aide pas |
| JSON → générateur → index.html | Toute ressource externe (vidéo) doit être gérée par le générateur et le JSON de leçon |
| État progression à 3 niveaux | Une vidéo passive s'intègre mal au moteur "faire → auto-vérifier → valider" qui est **le différenciateur** du produit |
| XENOPS fictif étiqueté | Les vidéos de démo doivent respecter le même étiquetage "démonstration, pas résultat réel" |

---

## Verdict par option d'insertion

| Option | V1 | V2 | Pourquoi |
|---|---|---|---|
| Embed YouTube/Vimeo dans la leçon | ❌ | ⚠️ | Casse le hors ligne ; réseau requis ; dépendance à une plateforme tierce |
| MP4 embarqué en base64 dans index.html | ❌ | ⚠️ | Fichier unique passe de 100 Ko à plusieurs Mo ; transfert mobile pénalisé |
| Vidéo externe **optionnelle** (lien sortant, marqué « nécessite internet ») | ✅ Acceptable | ✅ | Ne casse rien : le cœur reste hors ligne, la vidéo est un bonus |
| **Démos animées SVG/CSS dans l'activité HTML** | ✅ **Recommandé** | ✅ | Hors ligne, léger, interactif — cohérent avec la philosophie du produit |
| Storyboard cliquable (étapes révélées au clic) | ✅ Recommandé | ✅ | Pédagogiquement supérieur : l'utilisateur **agit** au lieu de regarder |
| Vidéo de démonstration pour la **page de vente** (hors produit) | ✅ **Fort ROI** | ✅ | Conversion commerciale, ne touche pas au produit |

---

## Mon avis (revu après examen du dépôt)

1. **Pas de vidéos dans les leçons pour V1.** Le différenciateur du livrable est précisément d'être interactif, hors ligne et autonome. Or une vidéo est **passive**, **en ligne** et **lourde** — elle dilue les trois forces du produit en même temps. Tous les concurrents (formations vidéo classiques) ont déjà des vidéos ; ils n'ont pas ce prototype interactif. Ne pas se battre sur leur terrain.

2. **Remplacer chaque besoin vidéo par une animation.** Les 4 cas où la vidéo semblait nécessaire (biais abstraits, workflow multi-IA, démonstration d'activité, gestes anti-biais) se traitent avec :
   - des séquences SVG/CSS révélées par étapes dans l'activité HTML (ex. : plausibilité → preuve animé en 4 frames cliquables)
   - un storyboard interactif pour le workflow ChatGPT → Claude → Gemini → synthèse
   - le mode "pas-à-pas" dans l'activité 1.1.2 (l'utilisateur voit l'effet de l'inversion des options en cliquant, pas en regardant)

3. **La seule vidéo à fort ROI pour V1 est commerciale, pas pédagogique** : un screen recording de 60-90 secondes montrant le prototype réel (`index.html`) qu'on ouvre, une leçon, une activité, une validation. Elle va sur la page de vente Gumroad. Elle vend l'expérience réelle du produit sans modifier le produit.

4. **Préparer le terrain sans expédier de vidéo** : ajouter au schéma JSON des leçons un champ optionnel `videoUrl` (vide en V1). Le générateur l'ignore s'il est vide ; en V2, il affiche un lien externe avec la mention « nécessite une connexion internet — bonus optionnel ». Coût : quasi nul. Benefit : V2 vidéo-ready sans migration.

### Schéma JSON future-proof (extrait)

```json
{
  "schemaVersion": 1,
  "lesson": {
    "id": "1.1.2",
    "title": "Décider : un assistant, un second avis ou une passion",
    "biases": ["Automation bias", "Ancrage de marque"],
    "antiBiasAction": "Écrire le livrable et le critère de réussite avant le chat…",
    "videoUrl": null,
    "videoNote": "Bonus optionnel — nécessite une connexion internet"
  }
}
```

---

## Si on produit quand même des vidéos (règles de garde-fous)

- **6 vidéos maximum en V2**, une par biais prioritaire, **≤ 90 secondes** chacune
- **Jamais dans `index.html`** : hébergées à part, accessibles par lien externe depuis une section « Bonus »
- Étiquetage obligatoire : « Démonstration — scénario fictif » (cohérent avec la règle XENOPS)
- Mention permanente : la vidéo ne remplace pas l'activité — l'activité reste le cœur validant
- La validation de leçon **ne dépend jamais** du visionnage de la vidéo

## Décision proposée

- **V1 :** 0 vidéo dans le produit + 1 vidéo démo pour la page de vente + animations interactives dans les activités HTML + champ `videoUrl` ajouté au schéma
- **V2 :** vidéos optionnelles par biais, en lien externe, pack « premium » — sans jamais toucher au cœur hors ligne

---
*Fichiers liés : `11_format-utilisation.md` (choix du format hybride), `15_perspective-automatisation.md` (V1 → V2), `12_commercialisation.md` (page de vente).*
