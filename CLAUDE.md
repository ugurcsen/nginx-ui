# NGINX UI - Agent Guidelines

Web-based NGINX management UI: Go (Gin) backend + Vue 3 frontend.
`AGENTS.md` is a symlink to `CLAUDE.md` — edit the target and both stay in sync.

## Commands

- Package manager: **Bun only** (`bun@1.3.14`). Use `bun install`; CI uses `bun ci`. Never npm/yarn/pnpm.
- Root `package.json` is a Bun workspace. Root scripts (`dev`, `lint`, `typecheck`, `build`) delegate to the `app/` workspace (`nginx-ui-app-next`) via `bun --filter`. `docs/` (VitePress) and `e2e/` (Playwright, separate deps) are distinct workspaces.
- Frontend: `bun run dev`, `bun run lint` / `bun run lint:fix`, `bun run typecheck` (vue-tsc), `bun run build`.
- Backend hot reload: `air` (`.air.toml`; builds `tmp/main` with `-tags=jsoniter,unembed,dev`, runs with `APP_ENV=dev APP_USER=air`).
- Backend tests (CI-equivalent): `GOWORK=off go test -tags=unembed -race -cover -count=1 ./...` — keep `-count=1` so cached results cannot hide race conditions.
- Backend codegen: `go generate ./cmd/...` regenerates version info; run before `go build`.
- i18n: `bun run gettext:extract` regenerates translation stubs in `app/src/language/`.
- Demo stack: `docker-compose -f docker-compose-demo.yml up`.

## Build tags & embedded frontend

- `app/app.go` embeds `app/dist` (plus i18n) unless built with `unembed`. A plain `go build` therefore requires `bun run build` first.
- `unembed`: serve the frontend from disk — used by tests and dev (no `app/dist` required at build time).
- `jsoniter`: release builds. Dev (`air`) uses `jsoniter,unembed,dev`.
- Go 1.26.x, module `github.com/0xJacky/Nginx-UI`.

## Dev servers

- Vite listens on port `3002` and proxies `/api` to `http://127.0.0.1:9001` by default (see `app/.env`, `VITE_PROXY_TARGET`). The backend's default port is `9000` (`app.ini`/`app.example.ini`); align `VITE_PROXY_TARGET` with your backend port.
- Run the backend with `air` in one terminal and `bun run dev` in another.

## Backend (Go)

- **Stack**: Gin, GORM, Gen (query simplification), Cosy framework (https://cosy.uozi.org/).
- **Layout**: `api/<module>/` API controllers; `model/` GORM models; `internal/<module>/` business logic and error handling; `router/` route registration; `settings/` configuration; `cmd/` subcommands + codegen; `mcp/` MCP server.
- Use Cosy for standardized CRUD, error handling, and database pagination.
- Ensure code is `gofmt`/`goimports` formatted before committing.

## Frontend (Vue)

- TypeScript; Vue 3 Composition API `<script setup>`; Vue 3.4+ features (`defineModel()`, `useTemplateRef()`, v-bind shorthand).
- Functional/declarative style, no classes; interfaces over types; named exports; descriptive names with auxiliary verbs (`isLoading`, `hasError`).
- Components: `src/components/<Component>/<Component>.vue` (CamelCase). Views: snake_case folders + CamelCase file, e.g. `src/views/system/About.vue`. API and types in `app/src/api/`.
- UI: Ant Design Vue + UnoCSS; Antdv `Flex` for responsive/mobile-first layouts.
- Many imports are auto-generated (unplugin-auto-import, unplugin-vue-components): vue/vue-router/pinia, `@/gettext`, `@/language` `T`, and AntDV components. Do not hand-add those imports.
- After frontend changes run `bun run lint`, `bun run lint:fix`, and `bun run typecheck`.

## Repo gotchas

- `.go/` at the repo root is a gitignored devcontainer dependency tree — exclude it from `find`/file searches.
- All code comments, documentation, and agent communication must be in English.

## Releases

- Follow the `release` skill (`.claude/skills/release/SKILL.md`): start from `dev`, run `./version.sh` (bumps `app/package.json`, rebuilds frontend, runs `go generate`), draft `release-notes-vX.Y.Z.md` (Features / Bug Fixes / Contributors), commit version-prep as `chore: prepare vX.Y.Z`, create the annotated tag, push `dev` + tag, publish via `gh release create ... --discussion-category Announcements`. GitHub Actions handles binaries, Docker, Homebrew, WinGet, and branch-sync automation.
