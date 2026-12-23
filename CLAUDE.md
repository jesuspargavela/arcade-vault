# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault is a platform for playing online arcade games and competing for the highest score. All UI copy is in Spanish.

The project follows Spec Driven Design through the `/spec` and `/spec-impl` skills from [Klerith/fernando-skills](https://github.com/Klerith/fernando-skills), installed with `npx skills@latest add Klerith/fernando-skills`.

## Commands

Package manager is pnpm (pinned in `package.json`).

```bash
pnpm dev                    # dev server
pnpm build                  # production build
pnpm lint                   # ESLint; pnpm lint <path> for a single file
pnpm exec tsc --noEmit      # type check
```

No test runner is configured.

## Architecture

There are two separate codebases here:

- **`app/`**: the real application (Next.js 16 App Router, React 19, TypeScript, Tailwind v4). It is still the untouched `create-next-app` starter.
- **`templates/`**: a working prototype of the whole product, used as the visual and behavioral reference to port into `app/`. It is not part of the build: plain JSX compiled in the browser by Babel, React 18 from a CDN, with components shared as `window` globals across script tags loaded in order by `Arcade Vault.html`.

### Prototype map

`app.jsx` is the root: it holds the current route and user, and passes `navigate`, `user` and callbacks down to the screens. Routing is a JSON object in `location.hash`, not real URLs.

| Route `name` | File | Screen |
| --- | --- | --- |
| `biblioteca` | `biblioteca.jsx` | Game library with search and category filter |
| `detalle` (+ `id`) | `detalle.jsx` | Game detail and its leaderboard |
| `player` (+ `id`) | `reproductor.jsx` | Game player: HUD, CRT frame, game-over modal |
| `auth` | `auth.jsx` | Sign in / sign up |
| `salon` | `salon.jsx` | Hall of fame, per game |

What is simulated, and so needs a real implementation rather than a port:

- **Games**: none is playable. The player screen shows a decorative arena and increments the score at random on a timer.
- **Leaderboards**: `seededScores()` in `data.jsx` generates them deterministically. Saved scores go to `localStorage` (`av_scores`) but are never read back.
- **Auth**: accepts anything and stores only a name in `localStorage` (`av_user`).

The game catalog (`GAMES`, `CATS`) is in `data.jsx`. Each game's `cover` is the name of a CSS class in `styles.css` that draws its cover art; there are no image files.

`styles.css` holds the full neon/CRT theme: color and font tokens as custom properties on `:root`, plus semantic classes (`av-*`, `btn`, `chip`, `card`). It uses the fonts Press Start 2P, JetBrains Mono and Courier Prime, whereas `app/layout.tsx` currently loads Geist.

### Next.js configuration

- `cacheComponents` and `partialPrefetching` are enabled in `next.config.ts`, so data fetching is dynamic by default and caching is opt-in with `use cache`. The `runtime` route segment config is not supported. `partialPrefetching` requires `cacheComponents`.
- Tailwind runs as a Turbopack loader (`@tailwindcss/turbopack`, set up in `next.config.ts`), not through PostCSS. There is no Tailwind config file; theme tokens go in `@theme` in `app/globals.css`.
- The `@/*` import alias maps to the repository root.
