# FitPal

AI nutrition coach: users log food in natural language over Telegram, and a LangGraph agent looks up macros and keeps a daily log. Logging food should feel like texting a friend.

## Commands

- Use `uv` for everything: `uv add`, `uv add --dev`, `uv run`, `uv sync`
- Before every commit: `uv run pytest tests/unit/ -v` and `uv run ruff check .`
- After service, model or tool changes: `uv run pytest tests/integration/ -v` (uses a real Supabase DB)
- After graph node or edge changes: `uv run pytest tests/graph_api/ -v -s` (starts its own server)

## Read before changing

- Tools, nodes or DB access: `docs/patterns/tool-first.md` and `docs/patterns/async-patterns.md`
- Graph state or graph input/output: `docs/patterns/state-schemas.md`
- User ID, profile, nutrition plan or daily log context: `docs/patterns/runtime-context.md`
- LLM calls: `docs/patterns/llm-config.md`
- Confirmation or commit flow: `docs/patterns/hitl-confirmation.md`
- Models or migrations: `docs/patterns/schema-management.md`

## Not obvious from the code

- Merging a change to `src/`, `bot/`, `prompts/` or dependencies into `main` deploys to production.
- Production auth is `src/security/internal_auth_middleware.py`. `src/security/auth.py` needs a LangGraph enterprise license and is not loaded in production.
- `dev@dev.fitpal.bot` and `e2e@test.fitpal.bot` are permanent Supabase auth users that Studio and the E2E tests depend on. Keep them.

## Agent skills

### Issue tracker

Work is tracked in GitHub Issues on `sandrusidoltst-a11y/fit_pal`, via the `gh` CLI. The repo is public. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default roles, with label names unchanged. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` (created when first needed) and `docs/adr/`. See `docs/agents/domain.md`.
