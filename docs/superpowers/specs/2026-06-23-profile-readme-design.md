# Design — README de profil GitHub (`Hamzouu/Hamzouu`)

**Date :** 2026-06-23
**Auteur :** Hamza Elaamely
**Objectif :** Un README de profil GitHub visuellement soigné et « propre », qui s'affiche en
haut de `github.com/Hamzouu`, dans l'esthétique du portfolio (`hamza-elaamely.ch`).

---

## Décisions validées

| Décision | Choix |
|---|---|
| Direction visuelle | **Signature sur-mesure** : bannière SVG custom + contenu curé + widgets discrets |
| Langue | **FR principal + EN court** (sous-titres / one-liners en anglais) |
| Ton | **Pro & sobre** (cible : recruteurs / PME suisses) |
| Sections incluses | Bannière · Intro · 3 casquettes · Projets · Stack · **Méthode** · **Parcours (repliable)** · Liens |
| Sections exclues | ❌ Carte stats GitHub (repos majoritairement privés → rendrait peu fourni) |

## Principes

- **Propre avant tout** : pas de soupe de badges, pas de GIF tape-à-l'œil, pas de widget générique.
- **Rendu garanti** : bannière = SVG statique commité dans le repo (`assets/`), pas de dépendance
  à un service externe qui peut casser. Badges = `shields.io` (stable, largement utilisé).
- **Source de vérité** : tout le contenu provient du portfolio `C:\Projet\Portfolio-v1`
  (`src/data/*.ts`, `messages/fr.json`). Aucune invention.
- **Aucune skill tierce installée** : les skills du registre trouvées étaient à faible confiance
  (< 1.1K installs, auteurs inconnus). Construction directe.

---

## Charte visuelle (reprise du portfolio)

- Fond sombre : `#0E0E0E`
- Texte : `#F5F5F5` (principal), `#A1A1AA` (secondaire)
- Accent : `#F97316` (orange, présent dans le portfolio — projet Orato) — un seul filet d'accent
- Typo bannière : sans-serif géométrique, graisse forte sur le nom, légère sur les sous-titres

---

## Structure du fichier `README.md`

### 1. Bannière signature — `assets/banner.svg`
SVG sur-mesure (~1280×320, responsive via largeur 100%), fond `#0E0E0E` :

```
HAMZA  ELAAMELY                              🇨🇭
Étudiant & Junior AI Consultant · Builder
── Veille → Test → Build ──
```

- Nom en grand, espacé.
- Sous-titre rôle.
- Tagline « Veille → Test → Build » soulignée d'un filet accent `#F97316`.
- Drapeau suisse / mention « Suisse » discret en coin.
- 100% statique (compatible rendu GitHub/camo).

### 2. Intro (FR + EN court)
> Je teste les outils IA dès leur sortie et je construis ce qu'ils rendent possible.
> _I test AI tools the day they ship — and build what they make possible._

### 3. Trois casquettes
Table compacte :

| 🎓 Étudiant | 🤖 Junior AI Consultant | 🛠️ Builder |
|---|---|---|
| Informatique de Gestion · ETML-ES | CIMO · via BS-Team | Inkly · co-fondateur |

### 4. Ce que je construis — Projets
Liste curée (3 projets, taglines exactes du portfolio) :

- **Inkly** — La prise de rendez-vous, sans se perdre dans les messages privés.
  `Mobile` · `Scoring` · `Chat` · `Claude Code`
- **Orato** — Le devis et le suivi de chantier, à la voix.
  `n8n` · `RAG` · `Voice`
- **Obsidian + Claude Code** — Un wiki de vie qui s'auto-organise (méthode Karpathy).
  `Obsidian` · `Claude Code` · `Markdown`

Lien optionnel vers la page projets du portfolio.

### 5. Stack / Boîte à outils
Badges `shields.io` (style `flat-square`, logos `simple-icons` quand dispo), groupés :

- **Au quotidien** : Claude Code · Claude · n8n · Hermes
- **Le reste** : Cursor · Codex · Copilot · Figma · Stitch · Gamma · ChatGPT · Higgsfield · NotebookLM · Ollama · Obsidian

### 6. Ma méthode — Veille → Test → Build
4 lignes sobres (source : `messages/fr.json` → `watch`) :

- **Sources** — X et une sélection de chaînes YouTube ; des profils précis (Karpathy) plutôt que les tendances.
- **Tri du bruit** — écarter vite les redites et la hype, ne garder que les vraies nouveautés.
- **Repérage** — isoler ce qui change la donne : un modèle, une méthode, un outil qui ouvre une possibilité.
- **Test** — le mettre en pratique tout de suite, sur un cas réel. La valeur se mesure à l'usage.

### 7. Parcours (repliable `<details>`)
Bloc `<details><summary>Mon parcours dans l'IA (2024 → 2026)</summary>` contenant la timeline
(source : `src/data/journey.ts`) :

- **Août 2024** · Cursor — premier site construit avec l'IA (DigitAll Service)
- **Nov. 2024** · Cursor — rules, sub-agents, MCP
- **Déc. 2024** · Ollama — modèles open source en local
- **Début 2025** · n8n — automatisation + couche IA (→ Orato)
- **Milieu 2025** · Copilot Studio — l'IA en entreprise (CIMO)
- **2025** · Inkly — un vrai système de développement
- **Fin 2025** · OpenClaw · Hermes · DeepSeek — l'agentic AI
- **2026** · Obsidian + Claude Code — le wiki auto-géré (Karpathy)

### 8. Liens
Badges `shields.io` : 🌐 Portfolio (`hamza-elaamely.ch`) · LinkedIn (`in/hamza-el-aamely`) ·
X (`@HamzaElAamely`) · ✉️ Email (`contact@hamza-elaamely.ch`).

---

## Mise en page technique

- Centrage via `<div align="center">` pour bannière / intro / badges.
- Bannière insérée via `<img src="assets/banner.svg" width="100%" alt="Hamza Elaamely — AI Consultant & Builder">`.
- Casquettes et projets en Markdown standard (table + listes) pour rester lisibles et accessibles.
- Parcours en `<details>` natif GitHub.
- Badges générés par `img.shields.io` (`?style=flat-square&logo=…&logoColor=…&color=…`).

## Livrables

1. `assets/banner.svg` — bannière sur-mesure.
2. `README.md` — contenu complet ci-dessus.
3. (Le README de test actuel est remplacé.)

## Hors périmètre (YAGNI)

- Pas de carte stats / streak / trophées.
- Pas d'animation SVG (SMIL non fiable sur GitHub).
- Pas de version EN intégrale (EN limité aux one-liners).
- Pas de skill tierce installée.
