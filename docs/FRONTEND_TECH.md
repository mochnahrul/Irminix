# Frontend Technical Guide

## Design System

Irminix uses a calm, warm alabaster editorial palette defined in `tailwind.config.ts`:

- **Canvas**: `#F7F5F0` (Warm Alabaster Paper)
- **Surfaces**: `#FFFFFF` (Card Surface), `#EFECE5` (Subtle Recessed Surface)
- **Primary Accent**: `#246A56` (Botanical Sage-Teal), `#9C7A3C` (Muted Brass Gold)
- **Typography**: `Instrument Serif` (Display), `Plus Jakarta Sans` (Headings), `Inter` (Body), `JetBrains Mono` (Stats, UIDs, Badges)
- **Element & Rarity Tokens (`src/lib/utils.ts`)**: `getElementStyle` (backed by internal `ELEMENT_STYLES`) plus unified rarity helpers (`getRarityStyle`, `getRarityBackdrop`, `getRarityAccent`).

---

## State Management & API Layer

- **`src/contexts/SessionContext.tsx`**:
  - Manages connected UID, `PlayerProfile`, and Guest mode in `localStorage` (`irminsul:uid`, `irminsul:guest`).
  - Wraps all `localStorage` reads/writes in `try/catch` for private/restricted browser safety.
  - Preserves saved UID across transient network/500 errors (only clearing `localStorage` on explicit `not found` / `invalid uid` errors).
  - Uses `loadedUidRef` and `activeUidRef` to avoid duplicate profile fetches after `connectUid` and prevent `refreshProfile` from restoring stale data after `disconnect()`.
- **`src/services/api.ts`**:
  - Typed `fetch` client with a 2-minute in-memory TTL cache for `GET` requests.
  - Attaches `Content-Type: application/json` only when `init?.body` is provided, preventing unnecessary CORS `OPTIONS` preflight requests on `GET` calls.
- **`src/App.tsx`**:
  - Coordinates the 7 primary tabs (`codex`, `tierlist`, `teams`, `planner`, `database`, `showcase`, `advisor`) and contextual deep-links (`openAdvisorFor`, `openCalculatorFor`).
  - Clears `plannerTarget` / `advisorTarget` when navigating away via `Navbar` so stale initial selections never linger, and surfaces a visible error banner if `fetchCharacters()` fails.

---

## Component Architecture

- **`src/components/layout/AppShell.tsx`**: Root layout wrapper using `overflow-x-clip` so sticky navigation works reliably across browsers.
- **`src/components/common/Navbar.tsx`**: Responsive 2-tier navigation (centered 7-tab pill bar on desktop with Framer Motion `layoutId`, scrollable mobile tab strip on `< md` screens).
- **`src/components/ui/RefinementSelector.tsx`**: Shared `R1–R5` passive refinement selector used in both `WeaponHoverPopover` and `DatabaseView`.
- **`src/components/characters/CharacterCodexView.tsx` & `CharacterCard.tsx`**: Search, horizontal-scrollable element/weapon filters, rarity toggle, and isolated hover-safe character cards with rarity top accent bars.
- **`src/components/build/CharacterBuildDetailView.tsx` & `WeaponHoverPopover.tsx`**:
  - Elemental hero banner, patch version badges, **Best** role indicator, and 3-card quick summary strip.
  - **Material Calculator** quick shortcut button (`onOpenCalculator(detail.id)`) jumping directly to the Calculator tab for the active character.
  - Recommended weapons with **Lv.1 / Lv.90 Base ATK & Substats** and interactive **R1–R5** hover/click popovers (`WeaponHoverPopover.tsx`), resetting `weaponRefineMap` & `hoveredKey` on character/role switches.
  - Artifact set bonuses (`4pc` and `2pc + 2pc`), Talent Priority with skill/burst icons, Combat Kit & Constellations tabs (responsive 2-col `sm` / 3-col `lg` popover alignment), and PNG card export (`html-to-image`).
- **`src/components/tierlist/TierListView.tsx`**: Version 7.2 tier rows (`S`–`D`) with Role, Element, Weapon, Rarity, and search filters plus isolated hover-safe portrait tiles.
- **`src/components/teams/TeamBuilderView.tsx`**: 4-slot party stage, searchable roster picker, active Elemental Resonances, triggerable reactions, and role balance tips.
- **`src/components/planner/FarmingPlannerView.tsx`**: Daily Talent & Weapon domain schedule (`Mon–Sun`) and Ascension/Talent Material Calculator (`From → To` ranges + Mora cost) supporting deep-linking via `initialSubTab` & `initialCharacterId` without locking the dropdown.
- **`src/components/database/DatabaseView.tsx`**:
  - Searchable Weapons (Lv.1/90 stats & R1–R5 passives), Artifacts, and Elements tabs (`Zap` icon + description for Elemental Reactions; `Users` icon + description + `RESONANCE_ELEMENT_MAP` element/requirement badges for Elemental Resonances).
  - `CharacterAvatarSpill` (`+N more`), **Best Used By** modals (`Escape` + `role="dialog"` + `aria-modal="true"` + body scroll lock), race-guarded weapon detail loading, and isolated `weaponDetailError` inside the modal.
  - *Manual Maintenance*: Update `RESONANCE_ELEMENT_MAP` in `DatabaseView.tsx` if new Elemental Resonances are added in future patches.
- **`src/components/showcase/UidShowcaseView.tsx`**: Player profile with endgame badges (`towerFloorIndex > 0` check, Imaginarium Theater, Stygian Onslaught), `refreshProfile` error banner, Top 12 showcase ranked by Character Value, **How Ranking Works** formula toggle, per-piece **Artifact Crit Value (CV) & Grade (`SS/S/A/B`)**, **Share Build Card** modal (`ShareShowcaseCardModal.tsx` with `Escape` close, clipboard `try/catch`, and timeout cleanup), and **Achievement Tracker** (`AchievementTrackerPanel.tsx` with isolated `guideError` & safe `localStorage`).
- **`src/components/advisor/AiBuildAdvisorView.tsx`**: Editorial hero card, quick-pick showcase characters, plain-language mode indicator (*Checking Your Equipped Build* vs *Recommended Build Plan*), advice styles (`Balanced`, `Min-Max`, `Short`), race-guarded analysis requests (`analyzeSeqRef`), and animated 5-dimension bars.
