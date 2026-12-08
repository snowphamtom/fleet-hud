<!-- Format follows the AGENTS.md convention, https://github.com/agentsmd/agents.md (MIT), commit d001185d792eb6402a58e4cbef1c228b309ec25d. Text written fresh from this repo's package.json/README; nothing copied. -->
# AGENTS.md — Fleet HUD

Guidance for coding agents working in this repo. Humans: see README.md.

## What this is
Phone-first PWA (Vite + React + TypeScript, `vite-plugin-pwa`) that shows the Drive process ring. Live data comes from Convex (`src/lib/convexClient.ts`, `src/lib/processLive.ts`); when offline or loading it falls back to `src/data/processSnapshot.json`. Served at https://snowphamtom.github.io/fleet-hud/ (Vite `base: '/fleet-hud/'`).

## Commands (from package.json / vite.config.ts)
| Command | Purpose |
|---|---|
| `npm ci` | Install from the lockfile |
| `npm run dev` | Dev server on port 5174 |
| `npm run build` | `tsc -b && vite build` |
| `npm run lint` | oxlint |
| `npm run preview` | Serve the build on port 4174 |
| `npm run deploy` | Build, then publish `dist` to the `gh-pages` branch — changes the live site |

There is no test script. Before committing, run `npm run build` and `npm run lint` (both exit 0 on 2026-12-08; lint reports warnings only).

## Rules
- Don't run `npm run deploy` unless the owner asked for a deploy; it publishes.
- Keep `base: '/fleet-hud/'` and the snapshot fallback; the app must render with no network.
- Never read, print or commit `.env` files; `.env.example` lists the names.
- Small, reversible commits. Update `package-lock.json` with any dependency change. Record outside code in CREDITS.md.
