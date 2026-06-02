# Fenbi VSCode Extension

粉笔题库 VSCode 扩展 — 题库、练习历史、历年真题。

## Build (dual pipeline)

```bash
pnpm run dev               # 同时监视 extension + webview
pnpm run compile           # clean → compile:ext → compile:web
pnpm run check             # eslint extension/ + tsc --noEmit (仅 extension 侧)
pnpm run package           # compile → vsce package
```

- **Extension side**: `tsc -p tsconfig.ext.json` → `out/` (Node.js, ES2022, Node16 module)
- **Webview side**: `vite build` → `media/` (React 19, Tailwind v4, shadcn/ui)
- Runtime asset resolution: Vite manifest (`media/.vite/manifest.json`) — see `extension/webview/renderWebviewHtml.ts`
- `vite.config.ts` has `emptyOutDir: false` — view + panel share media/ output dir

## Architecture

| Layer | Dir | Entry |
|-------|-----|-------|
| Extension | `extension/` | `extension/extension.ts` |
| Sidebar webview | `src/view/` | `src/view/main.tsx` (HashRouter) |
| Panel webview | `src/panel/` | `src/panel/main.tsx` (BrowserRouter) |
| Shared frontend | `src/shared/` → `src/components/`, `src/lib/` | shadcn/ui + cn() utils |

- Vite multi-entry: `panel` + `view` inputs → separate JS bundles in `media/`
- View uses `postMessage` for SPA navigation (HashRouter); Panel receives `routerInit` via postMessage
- `@/*` alias = `src/*` (configured in both tsconfig paths and vite resolve.alias)

## Key commands (registered in package.json)

| Command | Description |
|---------|-------------|
| `fenbi.refreshEntry` | Refresh webview, re-send config |
| `fenbi.navigateToTiku` | Navigate → `/` (题库) |
| `fenbi.navigateToHistory` | Navigate → `/history` |
| `fenbi.navigateToPastYears` | Navigate → `/pastYears` |

Activation: `onView:fenbi.webviewView`

## Configuration (VS Code settings)

- `fenbiTools.cookie` — **必填**，粉笔 cookie
- `fenbiTools.color`, `fenbiTools.backgroundColor`, `fenbiTools.fontSize`, `fenbiTools.needLineThrough`

## Tech stack quirks

- **pnpm 10** — do not use npm/yarn
- **Tailwind v4** — CSS-first config (`@import "tailwindcss"`), no `tailwind.config.ts`; dark mode via `.vscode-dark` custom variant
- **shadcn/ui** — base-nova style, `components.json` at root; install via `pnpm dlx shadcn@latest add ...`
- **Panel theme** — syncs VS Code theme via `data-vscode-theme-kind` MutationObserver (see `src/panel/main.tsx`)
- **Font** — `@fontsource-variable/geist` with explicit `@font-face` in `renderWebviewHtml.ts`
- **Test** — `extension/test/runTest.ts` is a stub (empty, needs setup)

## Gotchas

- `pnpm run check` only lints `extension/**/*.ts` — frontend (`src/`) is **not** linted or typechecked by that command
- `pnpm run clean` deletes both `out/` and `media/`
- `media/` is gitignored; the `.vscodeignore` excludes `extension/`, `src/`, and `.agents/` from the VSIX
- Image CSP allows `https://*.fenbike.cn` and `https://*.fbstatic.cn` (see CSP in `renderWebviewHtml.ts`)
- API requests go through fenbi backend; use `Fenbi` output channel (`fenbiChannel`) for debug logging
- `tsconfig.ext.json` has `paths: { "@/*": ["./src/*"] }` — extension code can use `@/` alias for shared types
