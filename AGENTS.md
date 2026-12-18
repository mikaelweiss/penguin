# penguin

Runs one TypeScript workflow file as a live process, with any coding agent CLI.
Bun workspaces plus Nx. Bun is the runtime and package manager; never use npm, pnpm, or yarn.

## Commands

    bun install
    bun run check        # root tsc, nx typecheck, nx test, eslint
    bun run desktop      # Tauri dev app (plain `vite` opens a browser where every invoke() throws)
    bun run docs         # serves docs/*.html via apps/docs
    cd packages/engine && bun test

Root `tsc` covers the Bun-side projects. `apps/desktop`, `packages/ui`, and
`packages/terminal` typecheck through their own configs via `nx run-many -t typecheck`.

## Boundaries

- Project tags in each `package.json` `nx.tags` drive `@nx/enforce-module-boundaries`
  in `eslint.config.js`. A new workspace needs a tag and a `depConstraints` entry in the
  same commit; an untagged project passes every boundary check.
- `packages/engine`: no DOM, no React. `packages/ui`: presentational only, no Tauri,
  no engine types. Anything needing `invoke()` or engine types goes in
  `apps/desktop/src/components`. Import `@workspace/ui/components/<name>`, never relative
  paths into `packages/`.
- `apps/desktop`: Vite must keep ignoring `src-tauri` and stay on port 1420 with
  `strictPort`. `app-icon.svg` is the only icon source; regenerate with `bun run icon`
  in `apps/desktop`.

## packages/terminal (vendored t3code terminal)

Never hand-edit `src/`. It is copied from t3code by `scripts/sync-t3-terminal.sh`, which
reapplies `packages/terminal/patches/*`. Fixes go upstream, in penguin's glue, or as a new
numbered patch generated with `git diff --relative=packages/terminal`. To upgrade, bump
`SHA` in the script, rerun, review the diff. `types/*.d.ts` is the hand-written public
API; update it if a resync changes the API.

## UI (apps/desktop, packages/ui)

`docs/ui.html` is the product UI spec. Tailwind v4, CSS-first: no `tailwind.config.js`.
Everything is stock shadcn (`radix-nova` style, neutral base, Geist Variable).

- Prefer, in order: `bunx --bun shadcn@latest search <term>` and install; compose
  installed primitives; only then write a component, and say that you did.
- Add components with `cd apps/desktop && bunx --bun shadcn@latest add <name>` and leave
  them where the CLI puts them. Never edit generated primitives in
  `packages/ui/src/components`; change appearance through variants and tokens. Run
  `bunx --bun shadcn@latest diff` before upgrading one.
- Tokens live only in `packages/ui/src/styles/globals.css`. Don't hand-edit its OKLCH
  variables; use `bunx --bun shadcn@latest apply --preset <name>`. Its `@source` lines
  make Tailwind scan the desktop app and terminal; a new React app needs a line.
- Semantic tokens only, no raw palette colors, no manual `dark:` color overrides.
  `className` carries layout only. Icons are lucide `size-4`, colored with `text-*`.
- Dialogs only, never Sheet or Drawer. This deviation from stock shadcn is deliberate.
- The ui.sh `design`/`ui`/`ideas` skills conflict with shadcn; shadcn wins. Use ui.sh only
  for layout, spacing, responsive breakpoints, and typography.

`apps/docs` is a separate hand-authored surface with its own Tailwind build and no shadcn;
the ui.sh `design` skill applies there in full.
