# Irminix — Genshin Impact Build Guide & Profile

**Irminix** (inspired by *Irminsul*, refactored from *Genshin Prodigy*) is a stateless, database-free full-stack web application built with a calm, warm alabaster editorial interface. It unifies community-curated character build guides (`genshin-impact-helper-team/genshin-builds`), live game metadata & assets (`gi.yatta.moe`), real-time player showcase syncing (`Enka.Network`), an Achievement Tracker, and an AI Build Advisor (`Google Gemini 2.5 Flash` with a context-aware deterministic local engine fallback).

---

## Key Features

- **Character Builds Codex**: Filterable catalog of all Genshin Impact characters by Element, Weapon Type, Rarity (`4★`/`5★`), and text search. Each character detail page includes:
  - Patch-versioned community builds (`Build Updated` / `Released` badges) and a **Best** role indicator.
  - Ranked weapon recommendations with **Lv.1 / Lv.90 Base ATK & Substats**, interactive **R1–R5** refinement passives, and hover/click popovers.
  - Artifact set recommendations (`4pc` and `2pc + 2pc` mix) with hoverable set bonuses and role notes.
  - Main/Substat priorities, Talent priority with skill/burst icons, full Combat Kit & Constellations tabs, a **Material Calculator** quick shortcut, and **PNG Build Card Export**.
- **Tier List (Version 7.2)**: Role-aware character tier list (`S / A / B / C / D`) with Role (`Main DPS`, `Sub DPS`, `Support`), Element, Weapon, Rarity, and search filters. *(Requires manual patch updates — see [Manual Maintenance](#manual-maintenance-per-patch)).*
- **Team Comp & Synergy Checker**: 4-slot party builder that evaluates active **Elemental Resonances**, **Triggerable Elemental Reactions** (including Swirl & Crystallize), role balance, and actionable synergy tips.
- **Farming Schedule & Material Planner**:
  - **Daily Domains**: Talent Book & Weapon Ascension domain rotation (`Mon–Sun`), automatically highlighting characters present in your connected UID Showcase.
  - **Material Calculator**: Per-character Ascension & Talent material calculator (`From → To` stage/level ranges + total Mora cost), also reachable directly from any Character Build page.
- **Game Database**: Searchable encyclopedia of:
  - **Weapons** (with Lv.1/Lv.90 Base ATK & Substat, interactive R1–R5 passives, lore, and **Best Used By** character rankings).
  - **Artifact Sets** (2pc/4pc bonuses and **Best Used By** rankings).
  - **Elements & Reactions** (Reaction categories/scaling formulas + Elemental Resonances with element badges and party activation requirements).
- **My Profile (UID Quick-Connect)**: Zero-password Genshin UID lookup via **Enka.Network**, displaying Adventure Rank, World Level, Spiral Abyss, Imaginarium Theater, Stygian Onslaught, Top 12 showcase characters ranked by Character Value, 7-stat strip, 5-piece artifact inspector with **Crit Value (CV) & Grade (`SS/S/A/B`)**, and **Share Build Card** (PNG download + Discord Markdown copy).
- **Achievement Tracker**: Full catalog of 1,900+ achievements from `gi.yatta.moe` with category/status filtering, `localStorage` completion checklist synced per UID, and AI/deterministic **How to Unlock** walkthroughs.
- **Build Advisor**: Evaluates either your actual equipped UID showcase build (*Checking Your Equipped Build*) or target build plan (*Recommended Build Plan*) across 5 dimensions (`Weapon Fit`, `Artifact CV`, `Talents`, `ER Balance`, `Team Synergy`) with 3 advice styles (`Balanced`, `Min-Max`, `Short`).

---

## Data Sources

Irminix uses **no database**. All game data, builds, and player profiles are resolved dynamically from the following sources:

| Data Domain | Source | Refresh / Update Behavior |
|---|---|---|
| **Characters, Weapons, Weapon Curves, Artifacts, Talents, Constellations, Icons, Daily Domains, Material Plans, Achievements, Elemental Resonances** | [`gi.yatta.moe`](https://gi.yatta.moe/) (`api/v2/en/...` & `static/weaponCurve`) | **Automatic** (cached 6h–24h in backend memory) |
| **Character Build Guides** (Weapons, Artifacts, Main/Substats, Talent Priority, Role Notes, Best Role, Patch Metadata) | [`genshin-impact-helper-team/genshin-builds`](https://github.com/genshin-impact-helper-team/genshin-builds) (GitHub Tree + Raw JSON) | **Automatic** (cached 6h in backend memory) |
| **Player Profile, Showcase Characters, Equipped Gear & Endgame Progress** | [`Enka.Network`](https://enka.network/) (`api/uid/{uid}`) | **Live per UID** (cached 1–10 min per Enka `ttl`, bypassable via Refresh) |
| **Build Advisor & Achievement Unlock Walkthroughs** | **Google Gemini 2.5 Flash** (`gemini-2.5-flash`) + Local Deterministic Engine fallback | **On-demand** (cached 30m for Advisor, 24h for Achievement Guides) |
| **Tier List Rankings (`S`–`D`), Elemental Reactions Table, Resonance UI Badges** | **Manual / Static** in repository | **Manual** — must be updated by maintainers on new patches |

---

## Manual Maintenance (Per Patch)

When a new Genshin Impact version or new characters/mechanics release, update these locations manually:

1. **Tier List (`S`–`D` & Role Overrides)** — [`backend/app/services/tierlist_service.py`](backend/app/services/tierlist_service.py):
   - Update `TIER_OVERRIDES` (`"character-slug": ("S"|"A"|"B"|"C"|"D", "Main DPS"|"Sub DPS"|"Support")`).
   - Update `patchLabel` in `get_tier_list()` (currently `"Version 7.2"`).
   - *Fallback*: Characters omitted from `TIER_OVERRIDES` default to tier `"B"` with a role inferred from `roles`.
2. **Elemental Reactions** — [`backend/app/services/database_service.py`](backend/app/services/database_service.py):
   - Update `ELEMENTAL_REACTIONS` if new reactions or reaction scaling formulas are added.
3. **Elemental Resonance UI Badges** — [`frontend/src/components/database/DatabaseView.tsx`](frontend/src/components/database/DatabaseView.tsx):
   - Update `RESONANCE_ELEMENT_MAP` if new Elemental Resonances are introduced.
4. **Slug Aliases / Regions / Generic 2pc Mix Fallbacks** *(only when edge cases appear)*:
   - `YATTA_SLUG_ALIASES` & `REGION_MAP` in [`backend/app/services/catalog_service.py`](backend/app/services/catalog_service.py)
   - `GENERIC_SET_FALLBACKS` in [`backend/app/services/yatta_service.py`](backend/app/services/yatta_service.py)

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.12, FastAPI, Pydantic v2, `httpx` (shared keep-alive pool), GZip middleware, Bounded Async In-Memory TTL Cache (stateless, no DB) |
| **Frontend** | React 18, TypeScript, Vite 5, Tailwind CSS, Framer Motion, Lucide React, `html-to-image` |
| **External APIs & AI** | Enka.Network API, `gi.yatta.moe`, `genshin-impact-helper-team/genshin-builds`, Google Gemini 2.5 Flash (`google-genai`) |
| **Hosting** | Google Cloud Run (Backend) + Vercel (Frontend) |

---

## Project Structure

```text
Genshin Prodigy/
├── backend/
│   ├── app/
│   │   ├── api/                 # FastAPI routers (routes.py, auth.py)
│   │   ├── core/                # config.py, cache.py, http.py, constants.py, gemini.py
│   │   ├── schemas/             # Pydantic v2 camelCase schemas
│   │   └── services/            # catalog, community_builds, yatta, enka, database, tierlist, planner, achievement, ai
│   ├── .dockerignore            # Excludes .venv, .env, caches from Docker image
│   ├── .gcloudignore            # Excludes .venv, .env, caches from Cloud Run source upload
│   ├── Dockerfile               # Cloud Run container definition (PORT=8080)
│   ├── requirements.txt
│   ├── test_api.py
│   └── README.md
├── frontend/
│   ├── public/favicon.svg
│   ├── src/
│   │   ├── components/          # advisor, auth, build, characters, common, database, layout, planner, showcase, teams, tierlist, ui
│   │   ├── contexts/            # SessionContext (UID & Guest state in localStorage)
│   │   ├── lib/                 # Element palette, rarity helpers & Tailwind utilities (utils.ts)
│   │   ├── services/            # Typed API client with 2-min in-memory TTL cache (api.ts)
│   │   └── types/               # TypeScript domain types (genshin.ts)
│   ├── package.json
│   ├── tailwind.config.ts
│   └── README.md
├── docs/
│   ├── HIGH_LEVEL_ARCHITECTURE.md
│   ├── BACKEND_TECH.md
│   ├── FRONTEND_TECH.md
│   └── DEPLOYMENT.md
├── .env.example
├── .gitignore
└── README.md
```

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Required | Default | Description |
|---|---|---|---|
| `GEMINI_API_KEY` | No | `None` | Google Gemini API key for AI Build Advisor & Achievement Guides. Falls back to local deterministic engine when unset. |
| `FRONTEND_URL` | Yes (prod) | `http://localhost:5173` | Allowed CORS origin for the deployed frontend (e.g. `https://your-app.vercel.app`). |
| `ENKA_USER_AGENT` | No | `Irminsul/1.0 (Genshin Build Codex)` | `User-Agent` header sent to Enka.Network and `gi.yatta.moe`. |
| `GENSHIN_API_BASE` | No | `https://gi.yatta.moe/api/v2/en` | Upstream base URL for Yatta API. |
| `YATTA_ASSET_BASE` | No | `https://gi.yatta.moe/assets/UI` | Upstream base URL for Yatta UI icons. |
| `ENKA_API_BASE` | No | `https://enka.network/api` | Upstream base URL for Enka.Network API. |

### Frontend (`frontend/.env`)

| Variable | Required | Default | Description |
|---|---|---|---|
| `VITE_API_URL` | Yes (prod) | `http://127.0.0.1:8000` | Base URL of the FastAPI backend (no trailing slash). |

---

## Quickstart (Local Development)

### 1. Backend Setup
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```
- Swagger UI: `http://127.0.0.1:8000/docs`
- Health Check: `http://127.0.0.1:8000/health`
- Smoke Test: `python test_api.py`

### 2. Frontend Setup
```powershell
cd frontend
npm install
copy .env.example .env
npm run dev -- --host 127.0.0.1 --port 5173
```
- App URL: `http://127.0.0.1:5173/`
- Typecheck & Production Build: `npx tsc --noEmit --noUnusedLocals --noUnusedParameters; npm run build`

---

## Documentation

- [High-Level Architecture](docs/HIGH_LEVEL_ARCHITECTURE.md) — System overview, data sources matrix, request flows, caching, concurrency, and latency strategy.
- [Backend Technical Guide](docs/BACKEND_TECH.md) — FastAPI services, HTTP pooling, upstream resolvers, API reference, and manual patch update guide.
- [Frontend Technical Guide](docs/FRONTEND_TECH.md) — Design system, component tree, state management, responsive patterns, and caching.
- [Deployment Guide](docs/DEPLOYMENT.md) — Production deployment & redeploy workflows on **Google Cloud Run** (Backend) and **Vercel** (Frontend), plus troubleshooting.
