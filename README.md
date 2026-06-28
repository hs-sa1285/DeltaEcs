# The Prestige Atlas

An interactive, single-file catalogue of prestigious high-school opportunities — competitions, olympiads, research programs, and awards — curated for **internationally-eligible students** (with a dedicated scope for **Pakistan**). Built for [Project Delta](https://projectdelta.example).

**210 opportunities** across two scopes:

| Scope | Entries | Tiers (Diamond → Bronze) |
|---|---|---|
| 🌍 International | 187 | 7 · 19 · 47 · 66 · 48 |
| 🇵🇰 Pakistan National | 23 | 4 · 4 · 5 · 7 · 3 |

> Every International entry is something an international applicant (including a Pakistani student) can actually enter — US-citizen/resident-only programs are deliberately excluded.

---

## Quick start

This is a **self-contained `index.html`** — no build step, no dependencies, no server required.

- **Open locally:** double-click `index.html`.
- **Host free on GitHub Pages:** push this repo, then in **Settings → Pages**, set *Source = Deploy from a branch*, *Branch = `main` / `root`*. Your site goes live at `https://<your-username>.github.io/<repo>/`.
- **Drop into a Next.js / React app:** the file is portable. Either iframe it, or lift the `INTL` / `PK` arrays and the components into your stack.

---

## Features

- **Dual scope toggle** — International vs. Pakistan National, each with its own prestige ladder.
- **Five-tier prestige pyramid** — Diamond ▸ Platinum ▸ Gold ▸ Silver ▸ Bronze (Diamond is the apex). Clickable + keyboard-navigable.
- **Selectivity calibration** — maps participation-rate bands to the tiers, for quickly explaining "how impressive is this" to a student.
- **Search + rich filters** — by category (type), **subject discipline**, grade, region, deadline month, tier, and a "top-university priority" toggle.
- **Detail modal** — overview, at-a-glance facts, admissions impact, why-this-tier, alumni, official link, and a Verified/Estimate confidence badge.
- **Accessible & responsive** — keyboard focus, ESC-to-close, reduced-motion support, mobile layout. No `localStorage` or external calls.

---

## Subject categories

Every entry is tagged with one or more of 26 disciplines, so students can filter to their field:

`Mathematics` · `Physics` · `Chemistry` · `Biology` · `Medicine & Health` · `Computer Science` · `AI & Data` · `Engineering` · `Robotics` · `Astronomy & Space` · `Environment & Earth Science` · `Economics` · `Business & Entrepreneurship` · `Writing & Literature` · `Humanities & History` · `Social Science & Policy` · `Law` · `Languages & Linguistics` · `Arts & Design` · `Debate & Public Speaking` · `Geography` · `Chess` · `Research` · `Academics & Interdisciplinary` · `STEM (general)` · `Leadership & Service`

---

## The tier system

Tiers are about **prestige and selectivity**, not difficulty. Diamond is the apex; Bronze is a "notable, last-resort" tier (mostly accessible, commercial, pay-to-enter contests).

| Tier | Name | Meaning |
|---|---|---|
| 1 | **Diamond** | Elite — the world's most prestigious & selective |
| 2 | **Platinum** | Prestigious — near-apex, intensely competitive |
| 3 | **Gold** | Distinguished — strong international weight |
| 4 | **Silver** | Recognised — solid, attainable credential |
| 5 | **Bronze** | Notable — accessible; best treated as a last resort |

In the Pakistan scope the tiers are national: Tier 1 is the official, fully-funded route to the International Science Olympiads (the NSTC pathway under PIEAS + HEC).

---

## Editing the data

The opportunity data lives **inside `index.html`** as two JavaScript arrays — `const INTL = [...]` and `const PK = [...]`. The `data/intl.json` and `data/pk.json` files mirror that data in a readable, diff-friendly form for reference and bulk edits.

Each entry has these fields:

| Field | Meaning |
|---|---|
| `n` | Name |
| `cat` | Competition type (e.g. Olympiad, Essay competition) |
| `sub` | Subject categories (array; see list above) |
| `t` | Tier (1 = Diamond … 5 = Bronze) |
| `r` | Rank within tier (auto-assigned; ordering only) |
| `reg` | Region / eligibility scope (e.g. Global, International, USA-based) |
| `ctry` | Host country / organiser |
| `elig` | Eligibility detail |
| `gr` | Eligible grades (array) |
| `acc` | Selectivity / acceptance |
| `part` | Participation size |
| `dl` | Deadline detail |
| `dlm` | Deadline month (for the filter) |
| `tl` | Timeline |
| `res` | Result / awards |
| `cost` | Cost |
| `aid` | Financial aid |
| `url` | Official link |
| `desc` | Description |
| `sk` | Skills (array) |
| `imp` | Admissions impact |
| `hi` | Top-university priority (boolean) |
| `alum` | Notable alumni / outcomes |
| `just` | Why this tier |
| `v` | Verification status — `Verified — …` or `Estimate — …` |

To change the live page, edit the `INTL`/`PK` arrays directly in `index.html`. If you maintain the JSON files separately, regenerate the arrays from them before publishing.

---

## Caveats

- Only a subset of entries are **Verified** for the current cycle (the flagship olympiads, ISEF, RSI, John Locke, Zayed, etc.). Most carry an **Estimate** badge — confirm deadlines, hosts, and eligibility on the official site before relying on them, as rotating-host olympiads and dates change yearly.
- The **Bronze** tier intentionally includes accessible, commercial, pay-to-enter "olympiads" and quiz bees; their cards say so. They're listed for completeness, not as marquee credentials.
- This catalogue is a curation aid, not admissions advice.

---

*Add your own `LICENSE` file before publishing if you want to set usage terms (MIT is a common choice for open projects).*
