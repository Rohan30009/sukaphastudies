# APSC · UPSC · CDSE All-in-One Master Tracker

A self-contained static web app for **APSC CCE**, **UPSC CSE**, and **UPSC CDSE** preparation.

## Files Included
- `index.html` — The complete interactive tracker (works standalone; logo is also embedded inline)
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `logo.jpg` — Standalone copy of the tracker logo image
- `README.md` — Repo overview and GitHub Pages deployment steps

## What's Included
- **8,727 Prelims MCQs** mapped to the 7 official GS Paper-I syllabus topics (`1,061` Assam-tagged):
  - **APSC CCE Prelims**: 1,166 MCQs
  - **APSC Allied GS Exams**: 2,622 MCQs
  - **UPSC CSE Prelims (1995–2026)**: 2,515 MCQs
  - **UPSC CDSE GK (2007–2026)**: 2,424 MCQs
- **Mains PYQ Trackers**: Unified **APSC Mains** tracker + **UPSC Mains** tracker
- **Interactive MOCK TEST Builder** (fresh random shuffle, 2-hour auto-submit timer, full **Review & Recall** page):
  - **APSC Prelims Mock**: 100 Qs · 33% Assam (33 Assam + 67 General) · `+2 / −0.5` (Max 200)
  - **UPSC Prelims Mock**: 100 Qs · 0% Assam · `+2 / −0.667` (Max 200)
  - **CDSE GK Mock**: 120 Qs · 0% Assam · `+0.833 / −0.278` (Max 100)
- **Progress Persistence**: Saved automatically in browser `localStorage`.

## Host on GitHub Pages
1. Create or open your public repository on GitHub.
2. Extract this ZIP and upload **all files** (`index.html`, `.nojekyll`, `logo.jpg`, `README.md`) to the repository root (`main` branch).
   - *Note*: GitHub's web uploader may hide dotfiles like `.nojekyll`—use drag-and-drop or Git if it doesn't show up, or create an empty file named `.nojekyll` via **Add file → Create new file**.
3. Go to **Settings → Pages**.
4. Set **Source** to **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, and click **Save**.
