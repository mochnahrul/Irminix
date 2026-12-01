# High-Level Architecture — Irminix

## System Overview

**Irminix** is a stateless, database-free full-stack web platform with clean modular separation (`api/`, `core/`, `schemas/`, `services/` on the backend; `components/`, `contexts/`, `lib/`, `services/`, `types/` on the frontend). Persistent storage is replaced by a bounded async in-memory `TTLCache` on the server and browser `localStorage` on the client.

```mermaid
flowchart LR
    Browser["React 18 + TypeScript SPA\n(2-min Memory Cache + localStorage)"] -->|HTTPS JSON + GZip| API["FastAPI Backend\n(Bounded TTLCache + Shared httpx Pool)"]
    API -->|Character, Weapon, Relic, Domain & Achievement Data| Yatta["gi.yatta.moe API\n(Cloudflare CDN)"]
    API -->|Community Build Guides| Helper["genshin-impact-helper-team\n/genshin-builds (GitHub)"]
    API -->|Live Player UID Showcase & Endgame| Enka["Enka.Network API"]
    API -->|Build Advisor & Achievement Walkthrough| Gemini["Google Gemini 2.5 Flash\n(Local Engine Fallback)"]
```

---

## Data Sources & Ownership Matrix

| Domain | Primary Source | Secondary / Enrichment Source | Needs Manual Update? |
|---|---|---|---|
| **Character Catalog & Kit** | `gi.yatta.moe` (`/avatar`, `/avatar/{id}`) | `genshin-impact-helper-team/genshin-builds` | Only `YATTA_SLUG_ALIASES` / `REGION_MAP` if new edge-case slugs appear |
| **Build Guides (Weapons, Artifacts, Stats, Talents)** | `genshin-impact-helper-team/genshin-builds` | `gi.yatta.moe` (icons, Lv.1/90 weapon stats via `weaponCurve`, R1–R5 passives, 2pc/4pc bonuses) | `GENERIC_SET_FALLBACKS` only if a new generic 2pc token is added |
| **Tier List** | Hardcoded `TIER_OVERRIDES` (`tierlist_service.py`) | Character metadata from `gi.yatta.moe` | **Yes** — update `TIER_OVERRIDES` and `patchLabel` every Genshin patch |
| **Database: Weapons & Artifacts** | `gi.yatta.moe` (`/weapon`, `/reliquary`, `/weapon/{id}`) | Helper Team reverse-index (`recommendedFor`) | No |
| **Database: Elements** | `gi.yatta.moe` (`/elements` for Resonances) | Static `ELEMENTAL_REACTIONS` (`database_service.py`) + `RESONANCE_ELEMENT_MAP` (`DatabaseView.tsx`) | **Yes** — if new Elemental Reactions or Resonances are added |
| **Daily Domains & Material Planner** | `gi.yatta.moe` (`/dailyDungeon`, `/material`, `/avatar/{id}`) | — | No |
| **Player Showcase & Endgame** | `Enka.Network` (`/api/uid/{uid}`) | `gi.yatta.moe` & Enka static stores (`characters.json`, `loc.json`) | No |
| **Achievements & Walkthroughs** | `gi.yatta.moe` (`/achievement`) | Google Gemini 2.5 Flash (`_deterministic_guide` fallback) | No |
| **Build Advisor** | Google Gemini 2.5 Flash (`gemini-2.5-flash`) | `_deterministic_advisor` fallback + Enka showcase + Helper Team guide | No |

---

## Key Request Flows

### 1. Character Detail Resolution (`/api/characters/{identifier}`)
```mermaid
sequenceDiagram
    participant UI as Frontend
    participant Cat as catalog_service
    participant Yatta as gi.yatta.moe
    participant GitHub as Helper Team GitHub
    participant Enrich as yatta_service

    UI->>Cat: GET /api/characters/albedo
    par Concurrent Fetch
        Cat->>Yatta: /avatar (cached 6h)
        Cat->>GitHub: fetch_community_builds("albedo") (cached 6h)
    end
    Cat->>Yatta: /avatar/{id} (single-flight locked)
    Note over Cat,Yatta: If /avatar/{id} times out, fallback to /avatar summary (30s TTL)
    Cat->>Enrich: enrich_builds_with_yatta(builds) (Semaphore 4)
    Enrich-->>Cat: Weapons (Lv.1/90 + R1-R5) & Artifacts (2pc/4pc)
    Cat-->>UI: CharacterDetail JSON
```

### 2. Cloud Run Concurrency & Connection Pool Design
Early production deployments hit `PoolTimeout()` because cold-start warmup fired ~70+ concurrent GitHub/Yatta requests through a 30-connection pool. To prevent this:
- **Lightweight Startup**: `_warm_startup_caches()` in `app/main.py` only warms `get_all_characters()` (2 upstream requests).
- **Lazy Heavy Indexing**: `_get_gear_recommendations()` and `_get_character_material_map()` run lazily on demand with `asyncio.Semaphore(3)` and single-flight locks (`_GEAR_RECS_LOCK`, `_MAT_MAP_LOCK`).
- **Headroom in HTTP Pool**: `app/core/http.py` configures `max_connections=100`, `max_keepalive_connections=30`, `timeout=15s`, `pool=30s`, plus `User-Agent` & `Accept: application/json` headers for Cloudflare compatibility.

---

## Caching & Latency Strategy

1. **Bounded In-Memory TTL Cache (`app/core/cache.py`, `max_size=2000`)**:
   - **6 hours**: Character catalog, `CharacterDetail` (with `live_data`), Helper Team tree/builds, gear `recommendedFor` reverse-index, Yatta weapon/reliquary/dailyDungeon/material indexes, Achievement catalog.
   - **24 hours**: Individual weapon passive details, Yatta character material-plan details & material-to-character index, Enka+Yatta combined metadata stores, Gemini AI achievement walkthroughs.
   - **30 minutes**: Build Advisor evaluations (cache key includes showcase fingerprint: level, weapon, Crit Value, artifact sets, talents).
   - **1–10 minutes**: Enka.Network player UID profiles (respecting Enka `ttl`, bypassable via `?refresh=true`).
   - **30 seconds**: Partial `CharacterDetail` responses when `gi.yatta.moe/avatar/{id}` failed temporarily.
2. **Cache Poisoning Prevention & Retries**:
   - `fetch_yatta_json` (`app/core/constants.py`) retries once (0.4s backoff) on `429`/`502`/`503`/`504` or transport/timeout errors, and **never** caches empty/failed responses.
   - Local fallback responses from `irminsul-local-engine` triggered by transient Gemini errors are **not** cached so subsequent requests retry Gemini automatically.
3. **GZip Compression**: `GZipMiddleware(minimum_size=1000)` compresses large JSON payloads (e.g., 1,900+ achievements) by ~75%.
4. **Frontend Caching**: `src/services/api.ts` maintains a 2-minute in-memory TTL cache, while `SessionContext` and `AchievementTrackerPanel` persist UID sessions and achievement checklists in `localStorage`.
