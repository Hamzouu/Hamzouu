# Profile README Implementation Plan

> **For agentic workers:** Steps use checkbox (`- [ ]`) syntax. Verification is visual (Markdown/SVG render), not unit tests.

**Goal:** Build a clean, signature GitHub profile README for `Hamzouu/Hamzouu` with a custom SVG banner, sourced from the portfolio.

**Architecture:** Two committed files — a static custom `assets/banner.svg` (guaranteed GitHub render) and a `README.md` composing curated Markdown content + `shields.io` badges. No external widgets, no JS, no SMIL animation.

**Tech Stack:** SVG (static), GitHub-Flavored Markdown, shields.io badges.

## Global Constraints

- Language: **FR principal + EN court** (EN only for one-liners).
- Tone: **pro & sobre**.
- Palette: bg `#0E0E0E`, text `#F5F5F5` / secondary `#A1A1AA`, accent `#F97316`.
- Content source of truth: `C:\Projet\Portfolio-v1` — no invented facts.
- Excluded: GitHub stats card, animations, full EN translation, third-party skills.
- Must commit on `main` (profile README requires default branch) and push.

---

### Task 1: Custom SVG banner

**Files:**
- Create: `assets/banner.svg`

**Step details:**

- [ ] **Step 1:** Create `assets/banner.svg` — viewBox `0 0 1280 320`, `width=100%`. Dark rect bg `#0E0E0E`. Text: "HAMZA ELAAMELY" (large, `#F5F5F5`, letter-spacing), subtitle "Étudiant & Junior AI Consultant · Builder" (`#A1A1AA`), tagline "Veille → Test → Build" with a thin accent underline rect `#F97316`. "🇨🇭 Suisse" small, top-right. Use a web-safe font stack (`font-family="Segoe UI, Helvetica, Arial, sans-serif"`). All static.
- [ ] **Step 2:** Open the SVG in a browser to confirm it renders correctly (layout, no clipped text).
- [ ] **Step 3:** Commit: `git add assets/banner.svg && git commit -m "feat: add custom profile banner"`

---

### Task 2: README content

**Files:**
- Modify: `README.md` (replace test content)

**Step details:**

- [ ] **Step 1:** Replace `README.md` with full structure: centered banner img → intro (FR + EN italic) → 3 casquettes table → Projets list (Inkly/Orato/Obsidian+CC with tag badges) → Stack badges (Au quotidien / Le reste) → Méthode 4 lignes → `<details>` Parcours timeline → Liens badges. Copy taglines verbatim from `projects.ts`; method lines from `fr.json` watch; journey from `journey.ts`.
- [ ] **Step 2:** Verify all badge/img URLs and Markdown render (preview locally or eyeball syntax: balanced `<div>`, valid table, valid `<details>`).
- [ ] **Step 3:** Commit: `git add README.md && git commit -m "feat: clean profile README"`

---

### Task 3: Publish & verify

- [ ] **Step 1:** `git push origin main`
- [ ] **Step 2:** Confirm banner + README render on `raw.githubusercontent.com` / GitHub. Ask user to hard-refresh `github.com/Hamzouu`.

## Self-Review

- Spec coverage: banner ✓, intro ✓, casquettes ✓, projets ✓, stack ✓, méthode ✓, parcours repliable ✓, liens ✓, no-stats ✓.
- No placeholders: concrete content specified, sources named.
- Consistency: file paths (`assets/banner.svg`, `README.md`) consistent across tasks.
