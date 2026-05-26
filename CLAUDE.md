docs/base-standards.md

# El Espía del Día

Social multiplayer mobile game. Stack: React Native + Expo (mobile), Supabase (DB + Auth + Realtime + Edge Functions). No separate Node.js backend.

## Game Concept

Groups of 3–10 players share daily rounds. Each round: one secret player (the spy) receives a different topic than the others. Players must guess who the spy is based on everyone's answers. Seasons last 21 rounds (one per day) with cumulative scoring and a champion at the end.

## SDD Methodology

Order is always: spec → test → code. Never the reverse.
Read the spec in `/specs/` before writing any code.
If no spec exists, create it first.

### Spec structure
- `00-glosario.md` — domain vocabulary (source of truth for all terms)
- `01-grupos.md` — group creation and membership
- `02-temporadas.md` — 21-round seasons and champions
- `03-rondas.md` — round lifecycle
- `04-sorteo-espia.md` — spy selection algorithm
- `05-respuestas.md` — answer submission and visibility
- `06-votos.md` — voting system
- `07-reveal.md` — reveal and point calculation
- `08-monetizacion.md` — premium themes and ads

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Mobile | React Native | 0.76.9 |
| Mobile framework | Expo SDK | 54.0.0 |
| Mobile language | TypeScript (strict) | 5.3.3 |
| UI runtime | React | 18.3.2 |
| Status bar | expo-status-bar | ~2.0.0 |
| Database | PostgreSQL (via Supabase) | 17 |
| Backend platform | Supabase (Auth + Realtime + DB) | latest |
| Edge Functions | Deno + TypeScript | latest |
| Supabase client | @supabase/supabase-js | ^2.0.0 |
| Test runner | Jest | ^29.0.0 |
| Test types | @types/jest | ^29.0.0 |
| Test TS adapter | ts-jest | ^29.0.0 |
| Supabase CLI | supabase | ^2.101.0 |

## Critical Business Rules

- Spy selection ALWAYS happens in an Edge Function. Never in mobile.
- The API never exposes `spy_user_id` while a round is active.
- A user cannot vote for themselves.
- Only one active round per group at a time.
- Only one active season per group at a time.
- Round states: `waiting → answering → voting → reveal → closed`
- Each season has exactly 21 rounds (1 per day).
- `season_points` reset when a new season starts.
- `total_points` never reset.
- Minimum 3 members required to start a season.
- Group creator cannot leave while other members remain.

## Architecture

```
mobile (React Native + Expo)
    ↕ direct Supabase client (all reads/writes except spy and reveal)
Supabase
    ├── PostgreSQL 17 (groups, members, seasons, rounds, answers, votes)
    ├── Auth (user identity via auth.uid())
    ├── Realtime (direct subscriptions from mobile)
    └── Edge Functions
            ├── create-round  ← spy selection (sorteo)
            └── close-round   ← reveal + point calculation
```

Mobile talks directly to Supabase for everything except:
- `create-round` Edge Function: selects the spy randomly (server-side only)
- `close-round` Edge Function: calculates and credits points

## Key Commands

```bash
supabase start                          # local DB on port 54322
supabase functions serve                # local Edge Functions
supabase functions deploy [name]        # deploy to prod
cd mobile && npx expo start             # Expo dev server
cd mobile && npx expo start --ios
npm test                                # Jest tests from root
npm run test:watch
```

## Available Skills

- `enrich-us` — enrich a user story with technical details before implementing
- `commit` — create focused commits and PRs
- `code-auditing` — 6-phase code audit (security, performance, types, dead code)
- `adversarial-review` — independent red-team code review
- `update-docs` — update technical docs after changes
- `using-git-worktrees` — safe git worktree setup/cleanup
- `writing-skills` — create and validate new skills

## Conventions

- ES modules (`import`/`export`), never CommonJS
- `async`/`await`, never callbacks
- Explicit types, never `any`
- Spec and test descriptions in Spanish (domain language)
- All code, variables, comments, and commits in English
- Supabase client functions live in `mobile/src/lib/`
- No spy logic of any kind in mobile code

## Git Workflow

- Branch per feature: `feat/spec-01-grupos`
- Commit references spec: `feat(spec-01): create and join groups`
- Never commit directly to main

## Common Mistakes to Avoid

- Putting spy logic in mobile → always in Edge Function
- Using `require()` → use `import`/`export`
- Writing code without reading the spec first
- Calling Edge Functions for operations Supabase handles natively
- Exposing `spy_user_id` in any active-round API response
