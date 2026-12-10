# AGENTS.md

Repository guidance for the `typeahead` monorepo.

## Project Overview

This is a React typeahead component library implementing a high-performance prefix-matching search interface, developed alongside a Next.js demo application. The library follows strict UI principles:

- **One reflow per keystroke**: Layout changes only once after each keystroke
- **No result reordering**: Results maintain their initial order throughout the session
- **Reverse waterfall filtering**: Matching results flow upwards as typing continues
- **Instant backspace**: Cached results appear immediately when backspacing

## Architecture

### Monorepo Structure

- **Package manager**: `pnpm@11.10.0` (`pnpm-workspace.yaml` defines `apps/*`, `packages/*`, and a shared `catalog:` for `react`, `react-dom`, `@types/react`, `eslint`, and `typescript`)
- **Task runner**: Turborepo (`turbo`, root `turbo.json` + package configurations in `apps/examples/turbo.json` and `packages/eslint-config/turbo.json`)
- **Node.js**: `>=20`

Packages:

- `packages/typeahead` (`@tomocchino/typeahead`) — Private Just-in-Time internal React library exporting `./src/index.ts` and `./src/css/styles.css` (React/React-DOM declared as `peerDependencies` and `devDependencies`)
- `apps/examples` (`examples`) — Next.js 16 + React 19 demo application with Tailwind CSS v3 and Radix UI (demos: movies via TMDB API, actors, cities, states, emoji, strings)
- `packages/eslint-config` (`@repo/eslint-config`) — Shared ESLint v9 flat configs (`./base`, `./next`, `./react`)
- `packages/typescript-config` (`@repo/typescript-config`) — Shared TypeScript configs (`./base.json`, `./next.json`, `./react.json`)

### Core Typeahead Components

- `DataSource`: Token-based search engine with first-character-code bucketing for O(1) lookup, result caching for instant backspace, async `queryHandler` support, and insertion ordering by token count while preserving initial order within buckets
- `DataSourceEntry`: Searchable item with text, value, tokens, and keywords
- `Typeahead`: React component handling keyboard navigation, selection, and custom rendering
- Performance-critical: designed to filter hundreds of thousands of entries in <16ms

## Commands

Run commands from the repository root:

```bash
pnpm dev                # Run turbo run dev (starts apps/examples with Turbopack)
pnpm build              # Run turbo run build
pnpm check-types        # Run turbo run check-types (parallel via transit node)
pnpm lint               # Run turbo run lint (invalidates on @repo/eslint-config changes)
pnpm test               # Run turbo run test (Jest in @tomocchino/typeahead, cached)
pnpm test:watch         # Run turbo run test:watch (interactive Jest watch mode)
pnpm format             # Format *.ts, *.tsx, *.md with Prettier
pnpm exec turbo boundaries  # Verify workspace package boundaries
```

Run a single Jest test file:

```bash
pnpm --filter @tomocchino/typeahead exec jest src/main/DataSource.test.ts
pnpm --filter @tomocchino/typeahead exec jest src/util/parseTokens.test.ts
```

Inspect resolved task graph, inputs, outputs, and env config:

```bash
pnpm exec turbo run build lint check-types test --dry=json
```

## Turborepo Configuration & Conventions

- **Package configurations**: Framework-specific settings live in package-level `turbo.json` files (`"extends": ["//"]`). `apps/examples/turbo.json` owns Next.js `build` outputs (`[".next/**", "!.next/cache/**", "!.next/dev/**"]`), `.env*` build inputs (`["$TURBO_EXTENDS$", ".env*"]`), and `dev.passThroughEnv` (`["ACCESS_TOKEN"]`). `packages/eslint-config/turbo.json` scopes `build` and `transit` inputs to `["package.json"]` so ESLint rule edits do not bust `build`, `check-types`, or `test` caches while still invalidating `lint` via `dependsOn: ["^lint"]`.
- **Dependencies**: Install dependencies directly in the package that uses them; keep root `package.json` limited to repo-wide tooling (`turbo`, `prettier`). Use `"catalog:"` in `pnpm-workspace.yaml` to keep shared workspace versions aligned.
- **Package boundaries**: Never import across package boundaries with relative paths (`../`); declare internal dependencies with `"workspace:*"` and expose entrypoints via `package.json` `exports`.
- **Environment variables**: Turborepo runs in `strict` env mode. Register every new `process.env.*` variable in the owning package's `turbo.json` (`env` or `passThroughEnv`) and keep `.env*` files inside the app package rather than the repo root.
- **New tasks**: Register new workspace scripts in `turbo.json` (with `description`, `dependsOn`, `inputs`, `outputs`, `cache`, `persistent` as appropriate) and root `package.json` (`turbo run <task>`) instead of running scripts manually via `cd`.
- **Optional Remote Caching**: Local cache is active; run `pnpm exec turbo link` to enable Vercel Remote Caching across machines and worktrees.
- **Verification**: After modifying `turbo.json` or workspace manifests, run `pnpm exec turbo boundaries`, `pnpm build`, `pnpm check-types`, `pnpm lint`, and `pnpm test`.

<!-- BEGIN:turborepo-agent-rules -->

# This is NOT the Turborepo you know

Turborepo configuration, task behavior, and CLI commands can vary between installed versions and may differ from your training data. Resolve the `turbo` package from this file's directory or relevant workspace; in monorepos, it may not be visible from the repository root. For example, run `node -p "require.resolve('turbo/package.json')"` from a workspace that depends on `turbo`.

Read `docs/README.md` inside that installed package first, then read the relevant pages from its `docs/` directory before changing Turborepo configuration or commands. Heed deprecation notices. These bundled docs match the installed package version and are available without network access.

This block is written and re-added by `turbo` before repository-scoped commands when an AI agent is detected. In the Turborepo source repository, its template is defined in `crates/turborepo-cli/src/cli/agent_guidance.rs`. Removing the managed block while updates are enabled means a later qualifying invocation will add it again. Set `"agentGuidance": true` in the root `turbo.json` or `turbo.jsonc` to opt in; this does not remove an existing block. Keep the block committed with your work to avoid an uncommitted change on the next agent invocation.
<!-- END:turborepo-agent-rules -->
