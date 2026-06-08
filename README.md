# Self-Storage Mastery

An interactive, self-paced learning course that takes a complete beginner from zero
to a working understanding of self-storage investing — built from the MCQ Properties
*Self-Storage Investing Blueprint*.

**Live course:** _add your Vercel URL here once deployed_

---

## What it is

A single self-contained `index.html` (no build step, no dependencies) that runs a
gated, six-session course generated directly from `blueprint-source.html`:

- **6 sessions, 25 lessons** rewritten from the investor blueprint as step-by-step
  teaching, each ending with a "Key Takeaway".
- **Gated progression** — finish a session's lessons *and* pass its quiz to unlock the next.
- **Quizzes** with instant feedback and explanations; a **15-question final exam**.
- **Graduation certificate** (with the learner's name) on passing the final.
- **XP + progress bar**, a **searchable glossary**, and hover/tap term definitions.
- **Progress saved** to `localStorage`, so learners resume where they left off.

Design system: the MCQ "Storage" brand — crimson `#e34234`, charcoal, Poppins / Inter /
JetBrains Mono.

### Course map
1. **Storage 101** — recession-resilient demand, the 4 Ds, structural edge, the consolidation wave
2. **Demographics & the Buy Box** — buy box, the 7 SF mirage, RevPAF, competing with REITs
3. **Comps & Property Evaluation** — the comp matrix, two value-add engines, the zoning moat
4. **Sourcing & Underwriting** — deal flow, the NNN illusion, revenue vs occupancy, expenses, LOI→close
5. **Capital Raise & Pitch Deck** — the pitch matrix, break-even safety, dynamic pricing, rate growth
6. **Asset Mgmt & Tech Stack** — the tech stack, ancillary revenue, staffing models
+ **Final Exam & Graduation**

---

## Tech

- Pure static **HTML + CSS + vanilla JS** in one file. No framework, no build.
- Hosted on **Vercel** as a static site.

---

## Local preview

```bash
open index.html        # macOS — just open it
# or
npx serve .            # serve locally
```

---

## Deploy (Vercel)

### Option A — Git auto-deploy (recommended)
1. Push this repo to GitHub.
2. In Vercel: **Add New → Project → Import** this repo.
3. Framework preset: **Other**. Leave build & output settings empty. **Deploy.**
4. Every push to `main` now auto-deploys.

### Option B — CLI
```bash
npm i -g vercel
vercel login
vercel --prod
```

---

## Updating content

The lessons, quizzes, and glossary live in the `SESSIONS`, `FINAL_EXAM`, and
`GLOSSARY` data blocks near the bottom of `index.html`. Edit, commit, push — Vercel
redeploys automatically.

```bash
git add .
git commit -m "update lessons"
git push
```

---

## Files

| File                      | Purpose                                            |
|---------------------------|----------------------------------------------------|
| `index.html`              | The entire course app (served at the site root).   |
| `vercel.json`             | Static-site config + basic security headers.       |
| `blueprint-source.html`   | The original investor blueprint the course is built from. |
| `.gitignore`              | Keeps secrets (`.env`, keys) and junk out of git.  |
| `README.md`               | This file.                                         |

---

_MCQ Properties · Storage 101 · An Interactive Learning Course_
