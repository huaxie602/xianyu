# AGENTS.md — 闲鱼超级管家 (Xianyu Super Butler)

## Project overview
- Monolithic Python 3.11+ backend (FastAPI + Uvicorn) + React 19 TypeScript frontend (Vite 6 + Tailwind CSS 3)
- All-in-one 闲鱼 store automation: multi-account WebSocket messaging, AI-powered auto-reply/bargaining, virtual goods auto-delivery, order management
- SQLite (WAL mode) with a single large `db_manager.py` (1700+ lines, mixin-based). A `dao/` directory exists but is **not yet wired in** — keep changes in `db_manager.py` for now.
- Browser automation: Playwright + DrissionPage (Chromium)

## Start / build / dev commands

```bash
# One-stop local start (does DB migration → Playwright check/install → frontend build → API + accounts)
python Start.py                          # backend at localhost:8000 (or env API_PORT)

# Frontend dev (HMR, proxies to backend at localhost:8080)
cd frontend && npm run dev               # localhost:3000

# Frontend prod build only (output → ../static/)
cd frontend && npm run build

# Docker (app only)
docker-compose up -d                     # port 8080

# Docker with Nginx reverse proxy
docker-compose --profile with-nginx up -d
```

**Important:** `python Start.py` auto-builds the frontend via `npm install && npm run build` with a 5-min timeout. If Node.js/npm is unavailable, it skips the build and continues. The frontend dev server (`npm run dev`) proxies API calls to `localhost:8080`, but `Start.py` binds to `localhost:8000` by default — adjust vite.config.ts proxy targets or set `API_PORT=8080` to align them.

## File structure (what matters)

| Path | Role |
|---|---|
| `Start.py` | **Sole entrypoint.** Migrates DB, installs Playwright, builds frontend, creates CookieManager, launches all enabled account tasks, starts FastAPI in a daemon thread. |
| `reply_server.py` | FastAPI app creation (lifespan, CORS, route registration). Thin wrapper; real logic in `routers/`. |
| `shared.py` | Shared imports, Pydantic models, auth dependencies, helper functions. All routers import from here. |
| `db_manager.py` | **Monolithic DB layer** — users, sessions, cookies, orders, cards, keywords, AI settings, notifications, etc. Uses mixin imports from `mixins/`. |
| `config.py` | Loads `global_config.yml` via PyYAML. Singleton Config class with dot-notation get/set/save. |
| `cookie_manager.py` | Multi-account lifecycle: add/remove/update cookies, manage per-account keywords, instance pools. |
| `XianyuAutoAsync.py` | Core engine per account: WebSocket connection, message dispatch, auto-reply/delivery orchestration. |
| `ai_reply_engine.py` | OpenAI-compatible SDK wrapper with `_TimedLRUCache` (capacity 16, TTL 300s) for client reuse. |
| `utils/crypto.py` | Fernet symmetric encryption for sensitive DB fields (passwords, tokens). |
| `frontend/` | React SPA. `npm run build` outputs to `../static/`; `emptyOutDir: false`. Tailwind config at `tailwind.config.js`. |
| `routers/` | Modular FastAPI routers: auth, admin, orders, items, cards, keywords, notifications, cookies, schedules, delivery, system, analytics, login_methods. |
| `xianyu_mixins/` | Mixin classes for `XianyuAutoAsync`: connection, message, order, reply, item handling. |
| `prompts/` | AI prompt templates (txt) for classify, default, price negotiation, tech support. |

## Configuration & environment

- `global_config.yml` is **gitignored**. Fresh clones need it created or copied from a template.
- `.env` is also gitignored. Key env vars (most have sensible defaults via `docker-compose.yml`):
  - `API_PORT` — backend port (default 8000)
  - `DB_PATH` — SQLite file location (default `data/xianyu_data.db`)
  - `SQL_LOG_ENABLED` — defaults to `false` (was noisy)
  - `CORS_ORIGINS` — comma-separated, overrides hardcoded localhost defaults
  - `AI_REPLY_ENABLED` — toggle AI reply engine
  - `API_SECRET_KEY` — QQ reply message secret (env overrides code default)
- System settings (AI config, SMTP, notification channels) can be edited via frontend UI → persisted to `system_settings` DB table.

## Security constraints

- Passwords: **bcrypt** only. Old SHA-256 hashes auto-upgrade on successful login.
- Sensitive fields (passwords, tokens) encrypted/decrypted via `utils/crypto.py` Fernet before DB write/read.
- SQL injection: dynamic table names validated against `_ALLOWED_TABLES` whitelist in `db_manager.py`.
- Sessions: hourly background cleanup of expired JWT sessions via FastAPI lifespan.
- No hardcoded backdoor endpoints — removed (`test_token`).

## Gotchas

- **Docker port mismatch:** Dockerfile exposes 8080; `Start.py` defaults to 8000. Docker entrypoint likely overrides this — check if `entrypoint.sh` exists (it may be missing from the repo).
- **pnpm vs npm:** `Dockerfile` uses `pnpm`, but local dev and `Start.py` use `npm`. The `Dockerfile-cn` may also differ.
- **Frontend source directory ambiguity:** `Start.py` checks both `xy/` and `frontend/` as possible frontend sources.
- **No tests, no CI, no lint/formatter config.** There are no test suites, no `.github/workflows/`, no eslint/prettier/ruff config files in the repo.
- **Playwright auto-install:** `Start.py` attempts `playwright install chromium` automatically. This can take minutes on first run.
- **Windows UTF-8:** `Start.py` has extensive Windows console encoding setup (code page 65001, stdout rewrap). On Windows, some emoji/log characters may still break.
- **`secure_confirm_decrypted.py` / `secure_freeshipping_decrypted.py`:** Standalone modules for auto-confirm-receipt and auto-free-shipping — treat with care, they handle real financial transactions.
- **db_manager.py is the single source of truth for DB operations.** Despite `dao/` existing, the app is not wired to use it. All DB changes go through `db_manager.py` and its mixins.

## Frontend notes

- `vite build` outputs to `../static/` with `emptyOutDir: false` (don't wipe before build).
- Vite dev proxy targets `localhost:8080` — if backend is on 8000, either set `API_PORT=8080` or update proxy targets.
- CORS: frontend dev at 3000/3001/3002 is allowed. Add `CORS_ORIGINS` env var for other origins.
