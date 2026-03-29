# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

go-proxy-bingai is a Bing AI reverse proxy with a Go backend and Vue 3 (Vite) frontend. No databases or external infrastructure required. See `README.md` for full details.

### Running services

- **Go backend**: `go run main.go` (port 8080). Serves the pre-built frontend from `/web/` and proxies requests to `www.bing.com` / `sydney.bing.com`.
- **Frontend dev server**: `cd frontend && VITE_BASE_API_URL=http://localhost:8080 pnpm dev` (port 4000). Uses Vite HMR; proxies non-`/web` requests to the Go backend per `vite.config.ts`.

### Lint / Build / Test

- **Frontend lint**: `cd frontend && pnpm lint` — uses ESLint. Pre-existing errors in the repo (4 errors, 10 warnings); these are not regressions.
- **Frontend build**: `cd frontend && pnpm build` — outputs to `/web/` directory.
- **Go build**: `go build -o go-proxy-bingai main.go`
- No automated test suites exist in this project.

### Gotchas

- The `frontend/.env` file points `VITE_BASE_API_URL` to a remote server. For local dev, override with env var `VITE_BASE_API_URL=http://localhost:8080` or create `frontend/.env.local` (gitignored via `*.local`).
- `pnpm install` may warn about ignored build scripts for `esbuild` and `vue-demi`. This is expected with pnpm v10+; Vite still works because esbuild ships pre-built binaries.
- The chat interface shows a loading animation if it cannot reach Microsoft's Bing servers. This is expected in environments without direct access to `www.bing.com`.
- The Go module requires Go 1.20+; the environment has Go 1.22 which is compatible.
