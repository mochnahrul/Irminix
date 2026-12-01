# Irminix Frontend

React 18 + TypeScript + Vite 5 single-page application styled with a calm, warm alabaster editorial palette (`#F7F5F0` canvas, `#FFFFFF` paper surface, `#246A56` botanical sage-teal accent, `#9C7A3C` muted brass gold).

---

## Architecture Overview

- **Session & Persistence (`src/contexts/SessionContext.tsx`)**:
  - Manages connected Genshin UID, `PlayerProfile`, and Guest mode in `localStorage` (`irminsul:uid`, `irminsul:guest`).
  - Wrapped in `try/catch` for restricted/private browsing safety; preserves saved UID across transient network/500 errors and guards `refreshProfile` against mid-flight `disconnect()`.
- **Typed API Client (`src/services/api.ts`)**:
  - Domain types live in `src/types/genshin.ts`.
  - Maintains a 2-minute in-memory TTL cache for `GET` endpoints.
  - Only attaches `Content-Type: application/json` when a request `body` is present, avoiding unnecessary CORS `OPTIONS` preflight requests on `GET` calls.
- **Navigation & Deep-Linking (`src/App.tsx`, `src/components/common/Navbar.tsx`)**:
  - 7 primary tabs (`Builds`, `Tier List`, `Teams`, `Planner`, `Database`, `Profile`, `Advisor`).
  - Supports contextual deep-linking (e.g. **Analyze Build** → Advisor pre-filled with character & role; **Material Calculator** shortcut in Character Build → Planner directly on Calculator tab for that character), clearing targets cleanly when navigating away via Navbar.

---

## Component Map (`src/components/`)

| Directory | Key Components & Responsibilities |
|---|---|
| `layout/` | `AppShell.tsx` (`overflow-x-clip` for sticky navbar support) |
| `common/` | `Navbar.tsx`, `CharacterCard.tsx`, `LoadingSpinner.tsx`, `IrminsulLogo.tsx` |
| `ui/` | `badge.tsx`, `button.tsx`, `RarityBadge.tsx`, `RefinementSelector.tsx` (shared `R1–R5` bar) |
| `characters/` | `CharacterCodexView.tsx` (Element/Weapon/Rarity filters & search) |
| `build/` | `CharacterBuildDetailView.tsx`, `WeaponHoverPopover.tsx` (Lv.1/90 stats, R1–R5, artifacts, kit, PNG export, Material Calculator button) |
| `tierlist/` | `TierListView.tsx` (Version 7.2 `S–D` tier rows + filters) |
| `teams/` | `TeamBuilderView.tsx` (4-slot party stage, Resonances, Reactions, role balance) |
| `planner/` | `FarmingPlannerView.tsx` (Daily domains + Ascension/Talent Material Calculator) |
| `database/` | `DatabaseView.tsx` (Weapons, Artifacts, Elements & Reactions modals with `Escape`/`role="dialog"`, `RESONANCE_ELEMENT_MAP`) |
| `showcase/` | `UidShowcaseView.tsx`, `ShareShowcaseCardModal.tsx` (PNG + Discord copy), `AchievementTrackerPanel.tsx` (`localStorage` checklist + unlock guides) |
| `advisor/` | `AiBuildAdvisorView.tsx` (Showcase Audit vs Recommended Build Plan + 5-dimension bars) |
| `auth/` | `UidLoginView.tsx` (UID Quick-Connect & Guest entry) |

---

## Scripts

```powershell
npm install
npm run dev -- --host 127.0.0.1 --port 5173   # Start Vite dev server
npx tsc --noEmit --noUnusedLocals --noUnusedParameters  # Strict TypeScript check
npm run build                                 # Run tsc -b and build dist/
npm run preview                               # Preview production bundle locally
```

---

## Environment Variables

Copy `.env.example` to `.env`:

```env
VITE_API_URL=http://127.0.0.1:8000
```

- In production (Vercel), set `VITE_API_URL` to your Cloud Run backend URL **without a trailing slash**.
- See [`docs/FRONTEND_TECH.md`](../docs/FRONTEND_TECH.md) for detailed design tokens, responsive behaviors, and manual UI maintenance notes.
