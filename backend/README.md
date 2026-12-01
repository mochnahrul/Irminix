# Irminix Backend

Stateless FastAPI service powering the Irminix Genshin Impact Build Guide & Profile platform. Instead of a persistent database, it uses a bounded async in-memory TTL cache (`app/core/cache.py`, `max_size=2000`), single-flight `asyncio.Lock` guards, and a shared `httpx.AsyncClient` connection pool (`app/core/http.py`).

---

## Architecture & Key Design Choices

- **Stateless & Database-Free**: Designed to run as a single-worker (`--workers 1`) container on Google Cloud Run (`512Mi` RAM) with `--min-instances 0`.
- **Shared HTTP Pool (`app/core/http.py`)**: Persistent `httpx.AsyncClient` (`max_connections=100`, `max_keepalive_connections=30`, `timeout=15s`, `pool=30s`) with `User-Agent` & `Accept: application/json` headers to avoid Cloudflare bot/rate-limit drops and `PoolTimeout` errors.
- **Lightweight Cold Start (`app/main.py`)**: Startup warmup only preloads `get_all_characters()` (2 upstream requests). Heavy reverse-indexes (`_get_gear_recommendations`, `_get_character_material_map`) load lazily on demand with `Semaphore(3)` concurrency limits so cold starts never saturate the connection pool.
- **Cache Poisoning Prevention**: Upstream fetchers (`fetch_yatta_json`, `get_helper_team_index`, `_get_metadata_stores`, `get_all_characters`) only write to `TTLCache` when responses are valid and non-empty.
- **Graceful Degradation**:
  - If `gi.yatta.moe/avatar/{id}` times out, `catalog_service.get_character_detail` falls back to `/avatar` summary metadata + Helper Team builds (cached 30s so subsequent requests can retry).
  - If `GEMINI_API_KEY` is unset or Gemini fails/times out (15s), both `ai_service.py` and `achievement_service.py` fall back to deterministic local engines.

---

## Data Sources

| Source | Used For |
|---|---|
| **`gi.yatta.moe`** | Character metadata, talents, constellations, weapons, `weaponCurve`, artifact sets, daily domains, material plans, achievements, and elemental resonances |
| **`genshin-impact-helper-team/genshin-builds`** | Community build guides (weapons, artifacts, main/substats, talent priorities, role notes, `isBest` role flag, `lastUpdated`, `versionReleased`) |
| **`Enka.Network`** | Real-time player UID profile, showcase characters, equipped gear, and Spiral Abyss / Imaginarium Theater / Stygian Onslaught stats |
| **Google Gemini 2.5 Flash (`gemini-2.5-flash`)** | AI Build Advisor and Achievement unlock walkthroughs (with local deterministic fallback) |
| **Manual / Static** | Tier List (`app/services/tierlist_service.py`) and Elemental Reactions (`app/services/database_service.py`) |

---

## API Endpoints

| Method | Path | Description | Cache TTL |
|---|---|---|---|
| `GET` | `/health` | Service health and active `TTLCache` statistics | None |
| `GET` | `/api/characters` | Filterable character catalog (`vision`, `weapon`, `rarity`, `search`) | 6h |
| `GET` | `/api/characters/{identifier}` | Full character detail, builds, Lv.1/90 weapon stats, R1–R5 passives, kit, constellations | 6h (30s if partial) |
| `GET` | `/api/tier-list` | Version 7.2 character tier list grouped by role (`Main DPS`, `Sub DPS`, `Support`) | Uses catalog cache |
| `GET` | `/api/database/weapons` | All weapons from `gi.yatta.moe` with `recommendedFor` previews | 6h |
| `GET` | `/api/database/weapons/{weapon_id}` | Weapon Lv.1/90 stats, R1–R5 passives, lore, `recommendedFor` (`404` if not found) | 24h |
| `GET` | `/api/database/artifacts` | All artifact sets with 2pc/4pc bonuses and `recommendedFor` rankings | 6h |
| `GET` | `/api/database/elements` | Elemental Resonances (`gi.yatta.moe`) + Elemental Reactions (static) | 6h |
| `GET` | `/api/farming/daily` | Daily Talent Book & Weapon Ascension domains (`?day=monday..sunday`) | 6h / 24h |
| `GET` | `/api/planner/character/{identifier}` | Per-stage character ascension & talent material costs (`404` if not found) | 24h |
| `POST` | `/api/teams/analyze` | 4-character team analysis (Resonances, Reactions, role coverage, tips) | None |
| `POST` | `/api/auth/connect` | Zero-password UID Quick-Connect via Enka.Network (`400`/`404`/`429`/`502`/`503`) | 1–10m |
| `GET` | `/api/auth/profile/{uid}` | Retrieve or refresh (`?refresh=true`) player showcase & endgame stats | 1–10m |
| `GET` | `/api/achievements` | Full 1,900+ achievement catalog and categories from `gi.yatta.moe` | 6h |
| `POST` | `/api/achievements/guide` | Unlock walkthrough via Gemini 2.5 Flash or `_deterministic_guide` | 24h |
| `POST` | `/api/advisor` | Build evaluation (Showcase Audit or Recommended Plan) via Gemini 2.5 Flash or local engine | 30m |
| `POST` | `/api/cache/clear` | Clear in-memory `TTLCache` | — |

---

## Environment Variables

Copy `.env.example` to `.env`:

| Variable | Default | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | `None` | Enables Gemini 2.5 Flash for Advisor & Achievement Guides |
| `FRONTEND_URL` | `http://localhost:5173` | Allowed CORS origin in production |
| `ENKA_USER_AGENT` | `Irminsul/1.0 (Genshin Build Codex)` | `User-Agent` sent to Enka.Network & `gi.yatta.moe` |
| `GENSHIN_API_BASE` | `https://gi.yatta.moe/api/v2/en` | Yatta API base URL |
| `YATTA_ASSET_BASE` | `https://gi.yatta.moe/assets/UI` | Yatta UI asset base URL |
| `ENKA_API_BASE` | `https://enka.network/api` | Enka.Network API base URL |

---

## Local Development, Testing & Docker

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Verify syntax and API smoke tests:
```powershell
python -m compileall -q app
python test_api.py
```

Build & test the Cloud Run container locally:
```powershell
docker build -t irminix-api .
docker run -p 8080:8080 --env-file .env irminix-api
```

> **Cloud Run Note**: Keep [`backend/.gcloudignore`](.gcloudignore) intact so `gcloud run deploy --source .` never uploads `.venv/` or `.env`. See [`docs/DEPLOYMENT.md`](../docs/DEPLOYMENT.md) and [`docs/BACKEND_TECH.md`](../docs/BACKEND_TECH.md) for full details.
