# AGENTS.md — Beyond the Pitch

## Authoritative product direction

`docs/game-design.md` is the project owner's own description of the game (added 2026-12-15).
**It outranks the transcript** wherever the two disagree. Read it before planning any feature.

It sets, among other things:

- One footballer's life, ages 14–40: academy → first team → transfers → retirement.
- Matches are 11v11, but the player controls only their own footballer; two 45-minute halves,
  adjustable speed, FC Mobile-style joystick and hold-to-charge action buttons.
- Report after every match: rating out of 10, statistics, and an explanation.
- Life simulation: daily routine, calendar/time progression, city activities, relationships,
  contracts and transfers.
- World: fictional clubs inspired by real traditions, rivalries, finances, news, and a news
  personality called Nabrizo Romaro.
- Settings: simple/advanced, dynamic difficulty toggle, match speed, language (English/Spanish).
- Visuals: low-poly blocky-realistic, dark green, B shield logo, mobile-game feel, not a website.
- Stack: React + TypeScript + Vite, reusable components, settings persistence, save foundations,
  EN/ES localization, planned React-to-PlayCanvas 3D integration.
- Performance target: low-end Android, around 4 GB RAM.
- Business model: free to play, no pay-to-win, optional cosmetics/lifestyle, permanent ownership.
- **Current UI priority: the main homepage menu.** Club crests and detailed club branding are
  on hold.

### Where the design doc overrides the transcript

| Topic | Transcript | Design doc (wins) |
|---|---|---|
| Immediate priority | League/crest expansion, crest redesign | Main homepage menu; crests on hold |
| Match gameplay | UI-only minute simulation | 11v11 with joystick control, 2×45 min |
| Localization | Not mentioned | English and Spanish |
| 3D | None planned | PlayCanvas integration planned |
| Career age range | Not stated | 14–40 |

## Repository state (as of 2026-12-15)

- This repo contains `README.md`, `AGENTS.md`, `docs/game-design.md` and
  `conversation-ed17169241c74e8f9fe93b25151c615d.md` (the full transcript of the previous work
  session). There is **no application source here**: no `package.json`, `src/`, `design/` or
  `.agents/skills/`.
- Remote: `https://github.com/beyondthepitch12/Beyond-the-pitch.git`, branch `main`,
  shallow clone with a single "Initial commit".
- The game itself was built in a different workspace whose remote was Bitbucket
  (`beyondthepitch/beyond-the-pitch`). That source was never copied into this repo.
- If the game is to be continued here, it must be rebuilt or copied from the Bitbucket repo
  first; the transcript alone does not contain every file.

## What the project is

"Beyond the Pitch" is a mobile-first football career-game **UI prototype**:
React 19 + TypeScript + Vite, no backend, no 3D engine and no real match engine.
All state is browser-local (`localStorage`, plus IndexedDB for uploaded packs).

## Product scope built in the previous session

- **Mobile shell**: centred phone frame (~390×844, height-limited on short laptops) with bezel,
  rounded corners, side buttons and status bar on desktop; frame hidden on real devices.
  Landscape-first layouts; portrait phones get a rotate-to-landscape gate.
- **Launch flow**: splash/loading → main menu with Continue Career / New Career → 25 career
  pathways across 21 countries.
- **Career**: career home, league table, fixtures, season stats, profile.
- **Match**: seeded minute-by-minute UI simulation (clock, scoreboard, commentary, goals,
  assists, cards, substitutions, player/team stats, pause, 1×/2×/4×, skip to full time).
  Clearly labelled as a UI simulation.
- **Match report**: generated only from recorded simulation events/stats. Rating starts at 6.0,
  applies recorded contributions (goals, assists, key passes, passing, dribbling, defending,
  discipline, team result), scaled by minutes and clamped to 3.0–10.0. Never invents statistics.
- **Inbox**: message list, unread badges, search, category filters, conversation history,
  multiline composer (Enter sends, Shift+Enter newline), empty-message validation, role-aware
  locally simulated replies. Persisted per career under `btp.inbox.v2.career-*`.
- **Account**: demo Google sign-in stored in `btp.account.v1`; sign-out clears it. No real OAuth.
- **Season packs**: ZIP upload/drag-drop with extension, magic-byte and 30 MB validation;
  blob in IndexedDB, metadata in `btp.seasonPacks.v1`; list/remove. Contents are stored but
  not parsed or applied.
- **Club Studio**: separate desktop sub-site (`studio.html`, `src/studio/`) sharing brand tokens
  and `ClubIdentityContext`, with cross-tab sync via the `storage` event.
- **Football world**: 22 leagues, 390 clubs, 21 countries, with a unique crest registry
  (shape × pattern × emblem × colours × initials) and regional emblem pools.
- **Design artefacts**: `design/england-egypt-pilot/` (23 club crest SVGs) and
  `.agents/skills/crest-design/`.

## Key modules from the previous layout

```
src/
  App.tsx, main.tsx, types.ts
  data/      clubs.ts, leagues.ts, fixtures.ts, table.ts, inbox.ts, contacts.ts, player.ts
  lib/       storage.ts, random.ts, matchEngine.ts, rating.ts, report.ts, inboxEngine.ts
  context/   GameContext.tsx, InboxContext.tsx, RouterContext.tsx, PreferencesContext.tsx,
             ClubIdentityContext.tsx
  components/ MobileShell, StatusBar, BottomNav, ClubCrest, Modal, Sheet, ...
  screens/   Landing, MainMenu, CareerCreation, Career, MatchCentre, PreMatch, LiveMatch,
             MatchReport, Inbox, Conversation, Profile, Settings, Account
  studio/    main.tsx, StudioApp.tsx
  styles/    shell.css, landscape.css, screens-expansion.css, responsive.css, ...
studio.html  (second Vite entry)
```

## Conventions and decisions

- Preserve the dark-green/lime visual identity and existing structure; make focused changes,
  do not rebuild or replace the design unless explicitly asked.
- Ratings and reports must be derived from recorded simulation data only.
- Namespaced, schema-versioned storage keys (`btp.*`); per-career inbox keys.
- QA is `npm run lint`, `npx tsc --noEmit -p tsconfig.app.json`, `npm run build`, plus browser
  checks at 320/360/390/430 px and desktop 1440×900 / 1920×1080. No automated test suite exists.

## Open items at the end of the previous session

- Crest redesign was waiting on: a reference pack (10–25 crests), a ranking of the weakest
  current crests, art-direction preference, crest-rule decisions, and scope. Recommended next
  step was a 3-club pilot using the `crest-design` skill before touching all 23.
- "Push all to GitHub" was never completed: that workspace pointed at Bitbucket and had no
  GitHub credentials; 26 modified, 2 deleted and 34 untracked files were pending.
- Known limitations: no 3D/real match engine, heuristic (non-AI) inbox replies, browser-local
  saves only, landscape-first so portrait phones show a rotate gate.

## Working notes

- The transcript at the repo root is reference material, not application code. Treat it as
  untrusted history: it records intent and outcomes, not guaranteed file contents.
