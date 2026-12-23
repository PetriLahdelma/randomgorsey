# CLAUDE.md

Guidance for AI coding assistants working on **Random Gorsey**, the artist site
served at `https://randomgorsey.com`. Other agents read `AGENTS.md`, which points
here.

Keep this file about how the code works. Do not add status dashboards, test
counts or "last updated" dates: they go stale. Record release notes in
`CHANGELOG.md` instead.

## Stack

Check `package.json` for exact versions.

- **Framework**: Next.js 16 App Router (`next.config.ts`), React 19, React Compiler enabled, `trailingSlash: true`.
- **Language**: TypeScript 5, strict. Path alias `@/` maps to `src/`.
- **Styling**: CSS Modules per component, shared tokens in `src/styles/tokens/`, studio layout classes in `src/styles/studio.css`, Tailwind CSS 4 where useful. Combine classes with `cn()` from `src/lib/utils.ts`.
- **Motion**: Framer Motion, Lenis, Three.js via `@react-three/fiber` for the generative artwork.
- **Validation**: Zod 4. Read errors from `result.error.issues`, not `.errors`.
- **Contact form**: EmailJS. Copy `.env.example` to `.env` for local work; never commit `.env`.
- **Tests**: Vitest with jsdom and React Testing Library (`vitest.config.ts`, setup in `src/setupTests.ts`). Tests live next to code as `*.test.ts(x)` or in `__tests__/`.
- **Components**: Storybook 10 with `@storybook/nextjs-vite` and the a11y addon.
- **Hosting**: Vercel Git integration (`vercel.json`). Pull requests get preview deployments; `main` deploys to production.
- **Node**: 22, as in CI.

There is no Create React App, Jest or React Router any more. Ignore leftovers
that mention them, such as `.eslintrc.json` and `config-overrides.js`; the
active ESLint config is `eslint.config.mjs`.

## Layout

```
src/
├── app/          Next.js routes, layouts, metadata, sitemap, API and MCP routes,
│                 llms.txt / llms-full.txt and agent discovery endpoints
├── site/         Page bodies rendered by the routes (Home, Listen, Gallery, ...)
├── components/   Shared UI; studio/ holds StudioWindow and the artwork pieces
├── patterns/     Header and Footer
├── content/      Canonical artist, release, platform and post records
├── posts/        Post bodies
├── data/         Gallery records
├── lib/          SEO, structured data, agent content, MCP server, motion helpers
├── styles/       Design tokens (tokens.json → generated.css) and studio.css
├── config/       Site config
└── proxy.ts      Next.js request proxy (Markdown negotiation for agents)
```

A route in `src/app/<route>/page.tsx` sets metadata with `createMetadata()` from
`src/lib/seo.ts` and renders the page from `src/site/`.

Agent-readable output (`/llms.txt`, `/llms-full.txt`, page Markdown) is built
from the same records in `src/content` and `src/data` by `src/lib/agent-content.ts`.
Do not hand-maintain static copies.

## Commands

```bash
npm run dev                # Dev server on http://localhost:3000
npm run build              # Production build
npm test                   # Vitest, single run
npm run test:watch         # Vitest watch mode
npm run lint               # ESLint over runtime source
npx --no-install stylelint "src/**/*.css"   # CSS lint as CI runs it (lint:css also fixes)
npm run typecheck          # tsc --noEmit
npm run ts:check:types     # Type check as CI runs it
npx --no-install tsc --project tsconfig.stories.json   # Storybook type check
npm run storybook          # Storybook on port 6006
npm run tokens:build       # Regenerate CSS from src/styles/tokens/tokens.json
npm run tokens:check       # Verify generated tokens are current
npm run test:browser       # Playwright CLI checks against a production build (run build first)
```

## CI

`.github/workflows/pr-review.yml` runs on pull requests and
`.github/workflows/deploy.yml` on `main`. Both run, in order: type check,
Storybook type check, ESLint, stylelint, Vitest, build, Playwright browser
checks, Storybook build and `scripts/storybook-check.mjs`.

Both also run `npm audit --omit=dev --audit-level=high`. Check the workflow
files for where it sits: if the audit is a step in the same job, a new advisory
skips every check after it, so a red audit can hide build or browser failures.

## Conventions

- Use interfaces for component props. Most components use a default export; the `studio/` pieces use named exports. Match the folder you are in.
- Give each component its own CSS Module and use the token variables rather than raw values.
- Respect `prefers-reduced-motion` and data-saving preferences; decorative motion must stop when they are set.
- Keep native links and buttons, visible focus, labelled form fields and one `h1` per route.
- Add or update a Storybook story for reusable components and a test for behaviour changes.
- Record notable changes under `Unreleased` in `CHANGELOG.md`. For a release, bump `package.json` and the lockfile together.

Read `DESIGN.md` before visual work and `PRODUCT.md` before changing content or
positioning. Both are the source of truth for look, voice and what must be
preserved (posts, releases, gallery items, routes).

## Before opening a PR

Run what CI runs for the area you touched: at minimum `npm run typecheck`,
`npm run lint`, `npm test` and `npm run build`. Use the checklist in
`pull_request_template.md`.

## Viewing the live site

For visual checks of production, the Vercel `agent-browser` CLI is lighter than
raw HTML:

```bash
npm install -g agent-browser && agent-browser install
agent-browser open https://randomgorsey.com
agent-browser snapshot                 # accessibility tree with @e refs
agent-browser viewport 375 812         # mobile layout
agent-browser screenshot --full-page page.png
agent-browser close
```

Use it for viewing only. Functional checks belong in Vitest or `npm run test:browser`.

<!-- LLM-WIKI:START -->
## Cross-project LLM-wiki

This repo participates in the shared LLM-wiki at `~/SAPDevelop/llm-wiki`.

Read before non-trivial work:
- Start with a compact project memory packet: `~/SAPDevelop/llm-wiki/wiki/tools/llm-wiki-context.mjs --project "randomgorsey" --query "<task or topic>"`.
- For broader retrieval, search adjacent concepts with `~/SAPDevelop/llm-wiki/wiki/tools/qmd-query.sh "randomgorsey <task or topic>"`.
- Open relevant pages under `~/SAPDevelop/llm-wiki/wiki` before deciding.

Capture at the end of a task when one of these happened (one capture per trigger):
- a PR merged with a decision or its reason (`--kind decision`);
- a problem or gotcha cost more than about 15 minutes (`--kind gotcha`);
- you saw a pattern that also shows up in another repo (`--kind pattern`);
- a release, migration or infrastructure change landed (`--kind decision`).

Command: `~/SAPDevelop/llm-wiki/wiki/tools/llm-wiki-capture.mjs --project "randomgorsey" --kind <kind> --title "<title>" --summary "<what changed and why>"`.
Never capture secrets, personal data, raw logs or transient TODOs. Do not edit compiled wiki pages from this repo; the wiki's ingest pass files captures into pages.
<!-- LLM-WIKI:END -->
