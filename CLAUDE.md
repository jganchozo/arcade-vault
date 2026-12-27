# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project state

`arcade-vault` is a retro arcade game portal (Next.js 16.4.6, React 19.3, TypeScript, Tailwind CSS v4). SPEC 01–04 in `specs/` are implemented. Routes: `/`, `/games`, `/games/[id]`, `/games/[id]/play`, `/hall-of-fame` and `/sign-in`. There is no backend: games live in `lib/games.ts`, and the session and scores are mocked in `localStorage` (`lib/mock-session.ts`). All UI text, ids and URLs are in English. `references/templates/` is the original design reference; don't edit it. There is no test framework.

## Commands

```bash
npm run dev      # next dev on http://localhost:3000 (Turbopack)
npm run build    # production build; also type-checks
npm run start    # serve the production build
npm run lint     # eslint (flat config: next core-web-vitals + typescript)
npx tsc --noEmit # type-check without building
```

## Next.js version caveats

This Next.js version postdates most training data. The bundled docs at `node_modules/next/dist/docs/` (`01-app/` for App Router: getting-started, guides, api-reference) are the source of truth — read the relevant page before using an API. Things that differ from older Next.js and are active in this project (`next.config.ts`):

- **`cacheComponents: true`** — data fetching is dynamic by default; opt into caching with the `"use cache"` directive plus `cacheLife` / `cacheTag`. Next prerenders a static shell and streams dynamic parts, so uncached dynamic data must sit under a `<Suspense>` boundary. The `runtime` route segment export is not supported (Node.js runtime only); older `experimental.dynamicIO` / `useCache` patterns are obsolete.
- **`partialPrefetching: true`** — `<Link>` prefetches one reusable App Shell per route (static parts only); per-link `prefetch={true}` fetches more. Requires `cacheComponents`.
- **`experimental.agentFeedback: true`** — `next dev` writes/restores a managed block in `AGENTS.md`. Don't strip it from diffs.
- Global route-typed helpers such as `LayoutProps<"/">` (used in `app/layout.tsx`) and `PageProps` are available without imports.

## Styling

Tailwind v4 is wired through a Turbopack loader rule for `*.css` in `next.config.ts` (`@tailwindcss/turbopack`), not a PostCSS config. `app/globals.css` imports only Tailwind's `theme.css` and `utilities.css`; Preflight is left out on purpose because the design relies on browser defaults. Theme tokens are CSS variables on `:root` (`--bg`, `--ink`, `--cyan`, `--magenta`, …), exposed to Tailwind through an `@theme inline` block (`bg-cyan`, `text-ink-dim`, `font-pixel`, …). Fonts are Press Start 2P, JetBrains Mono and Courier Prime, loaded with `next/font` in `app/layout.tsx`. The theme is always dark. There is no `tailwind.config.js`.

## Paths

`@/*` resolves to the project root (e.g. `@/app/...`).

## Skills

Always use `/frontend-design` when designing the user interface.