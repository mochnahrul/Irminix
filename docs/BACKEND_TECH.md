# Backend Technical Guide

## Directory Layout

- `app/main.py` — FastAPI initialization, `GZipMiddleware`, `CORSMiddleware`, lightweight background startup warmup (`_warm_startup_caches` → `get_all_characters()`), `lifespan` cleanup (`close_http_client`, `cache.clear`), and `/health` endpoint.
- `app/core/config.py` — Pydantic `BaseSettings` reading `.env` (`GEMINI_API_KEY`, `FRONTEND_URL`, `ENKA_USER_AGENT`, `GENSHIN_API_BASE`, `YATTA_ASSET_BASE`, `ENKA_API_BASE`).
- `app/core/cache.py` — Async-safe bounded `TTLCache` (`max_size=2000`) protected by `asyncio.Lock` with expired-first then oldest-entry eviction.
- `app/core/http.py` — Singleton `httpx.AsyncClient` (`max_connections=100`, `max_keepalive_connections=30`, `timeout=15s`, `connect=8s`, `pool=30s`) with `User-Agent` & `Accept: application/json` headers and event-loop lifecycle cleanup.
- `app/core/constants.py` — Shared `ELEMENT_MAP`, `WEAPON_TYPE_MAP`, `yatta_icon_url`, `safe_int`, and stampede-protected `fetch_yatta_json` helper (1× transient retry, never caches empty/failed responses, logs `type(exc).__name__`).
- `app/core/gemini.py` — Singleton `genai.Client` (`_get_gemini_client`) and `generate_gemini_json` using `client.aio.models.generate_content` with `gemini-2.5-flash`, 15s `asyncio.wait_for` timeout, markdown fence stripping, and strict `dict` validation.
- `app/api/routes.py` — Archive, Tier List, Database (`404` on unknown weapon ID), Farming/Planner (`404` on unknown character plan), Team Analyzer, Advisor, Achievement, and Cache endpoints under `/api`.
- `app/api/auth.py` — Zero-password UID Quick-Connect endpoints under `/api/auth`.
- `app/schemas/` — Pydantic v2 camelCase models (`character.py`, `database.py`, `planner.py`, `auth.py`, `advisor.py`, `achievement.py`).

---

## Services Breakdown (`app/services/`)

| Service | Responsibilities & Upstream Calls | Concurrency & Resilience |
|---|---|---|
| `catalog_service.py` | Merges Helper Team index + Yatta `/avatar` (`get_all_characters`), resolves `CharacterDetail` (`get_character_detail`) with `YATTA_SLUG_ALIASES` (`sangonomiya-kokomi` → `kokomi`, `kujou-sara` → `sara`). | Falls back to `/avatar` summary if `/avatar/{id}` times out (cached 30s); caches full `live_data` responses for 6h (`CATALOG_TTL`). |
| `community_builds_service.py` | Fetches GitHub repo tree once (`_TREE_LOCK`), resolves role-level or character-root JSON files (`weapons.json`, `sets.json`, `main.json`, `sub.json`, `talents.json`, `notes.json`, `metadata.json`), normalizes `isBest`, `lastUpdated`, `versionReleased`. | `_TREE_LOCK` prevents GitHub API (60 req/hr) stampedes; `safe_int` & null guards protect JSON parsing. |
| `yatta_service.py` | Enriches build weapons (icons, rarities, substats, Lv.1/Lv.90 Base ATK & Substat via `weaponCurve`, R1–R5 passives via `extract_weapon_affix`) and artifact sets (icons, 2pc/4pc bonuses, `GENERIC_SET_FALLBACKS` for 2pc mix tokens). | Uses `asyncio.Semaphore(4)` for `/weapon/{id}` detail fetches and shares `fetch_yatta_json`. |
| `database_service.py` | Serves Weapons, Artifact Sets, and Elemental Reactions/Resonances; builds `recommendedFor` reverse-lookup maps (`_GEAR_RECS_LOCK`) from Helper Team builds. | Runs lazily on demand with `asyncio.Semaphore(3)`; only caches non-empty reverse-indexes; `get_database_weapon_detail` returns `None` → HTTP `404` for missing IDs. |
| `tierlist_service.py` | Provides Version 7.2 character tier list (`S`–`D`) mapped by role (`Main DPS`, `Sub DPS`, `Support`) and exports `infer_role_group`. | Pure in-memory over `get_all_characters()`; unmapped characters default to tier `"B"`. |
| `planner_service.py` | Fetches daily `gi.yatta.moe` domains (`dailyDungeon` + `material`), builds material-to-character reverse map (`_MAT_MAP_LOCK`), calculates per-stage ascension/talent costs, and runs 4-slot team synergy analysis. | `_build_character_material_map` runs lazily with `Semaphore(3)` sharing `irminsul:yatta:detail:{av_id}` cache keys; `safe_int` & null guards on `upgrade.promote`. |
| `enka_service.py` | Fetches Enka.Network UID profiles, resolves newer characters/weapons/relics via `gi.yatta.moe` + Enka static stores (`ENKA_STORE_TTL=24h`), computes Artifact Crit Value (CV) & endgame stats. | Maps HTTP `400`/`404`/`424`/`429` & `ValueError` (`JSONDecodeError` → `502`); only caches `stores` if non-empty; uses `safe_int` on all numeric fields. |
| `achievement_service.py` | Normalizes 1,900+ achievements from `gi.yatta.moe/achievement` and generates unlock walkthroughs via `generate_gemini_json` (`gemini-2.5-flash`) or `_deterministic_guide`. | Never caches empty catalogs; validates `steps` list & `tip` string from Gemini. |
| `ai_service.py` | Evaluates builds with `generate_gemini_json` (`gemini-2.5-flash`) or `_deterministic_advisor` (`scholar`, `strategist`, `concise` tones, `4pc Marechaussee Hunter` / `Obsidian Codex` CR awareness). | Places `playerShowcase` before compact `curatedGuide` in prompt so `[:4500]` never truncates player stats; cache key includes `critValue` & artifact `setName`s. |

---

## Manual Maintenance Guide (Patch Updates)

While character, weapon, artifact, domain, and achievement data sync automatically from `gi.yatta.moe` and `genshin-impact-helper-team`, the following items are **manually maintained** in the backend:

1. **Tier List (`app/services/tierlist_service.py`)**:
   - Update `TIER_OVERRIDES` whenever new characters release or meta rankings shift.
   - Update `patchLabel` in `get_tier_list()` (currently `"Version 7.2"`).
2. **Elemental Reactions (`app/services/database_service.py`)**:
   - Update `ELEMENTAL_REACTIONS` if HoYoverse introduces new elemental reactions or changes reaction scaling formulas.
3. **Slug & Region Mappings (`app/services/catalog_service.py`)**:
   - `YATTA_SLUG_ALIASES`: Add entries when `gi.yatta.moe` character names differ from `genshin-builds` folder slugs (e.g., `"sangonomiya-kokomi": "kokomi"`).
   - `REGION_MAP`: Add new nations if `gi.yatta.moe` introduces new region keys.
4. **Generic 2pc Artifact Mix Fallbacks (`app/services/yatta_service.py`)**:
   - `GENERIC_SET_FALLBACKS`: Add entries if `genshin-builds` introduces new generic 2pc shorthand keys (e.g., `emset`, `atkset`).
