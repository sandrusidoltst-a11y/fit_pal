# Production auth flow

How a Telegram message travels through the code, and what is checked at each step.
Example: a registered user replies "ok" to a food confirmation.

```mermaid
flowchart TD
    TG["Telegram<br/>knows the chat_id"]

    subgraph BOT["Bot program (fitpal-bot)"]
        AIO["aiogram webhook handler<br/>checks WEBHOOK_SECRET"]
        HM["handle_message<br/>bot/gateway.py<br/>has a session? if not, asks for the invite code"]
        HAM["_handle_authenticated_message<br/>bot/gateway.py<br/>takes user_id from the session"]
        CL["_call_langgraph<br/>bot/gateway.py<br/>adds X-Internal-Token, puts user_id in context"]
        AIO --> HM --> HAM --> CL
    end

    subgraph SRV["Server program (langgraph-server)"]
        MW["InternalTokenMiddleware<br/>src/security/internal_auth_middleware.py<br/>wrong or missing token: 401"]
        CTX["ContextSchema<br/>src/context.py<br/>holds user_id"]
        CONF["confirmation_node<br/>reads the ok"]
        COM["commit_node<br/>reads runtime.context.user_id"]
        TOOL["log_food_entry (@tool)<br/>src/services/daily_log_service.py<br/>opens the DB session"]
        MW --> CTX --> CONF --> COM --> TOOL
    end

    DB[("Supabase<br/>daily_logs row with user_id")]

    TG --> AIO
    CL -->|HTTP| MW
    TOOL -->|SUPABASE_DB_URL| DB
    HM -->|"service key: find or create user<br/>DB URL: read profile"| DB
```

## The checks

| Check | Question it answers | Where |
|---|---|---|
| `WEBHOOK_SECRET` | Did this come from Telegram? | aiogram, webhook mode only |
| `BOT_PASSPHRASE` (invite code) | May this person use the bot? | `handle_message`, only when the chat has no session |
| `INTERNAL_API_SECRET` | Did this request come from the bot? | `InternalTokenMiddleware`, every path except `/ok` |
| `SUPABASE_DB_URL`, `SUPABASE_SERVICE_KEY` | May this program use the database / Auth admin API? | Supabase |

## Good to know

- The shared secret identifies the bot, not the end user. The server uses the `user_id` the bot sends.
- The middleware is switched on by `http.app` in `langgraph.production.json`. `langgraph.json` (local dev) does not use it.
- No user JWT is used in this flow. `src/security/auth.py` validates Supabase JWTs, but neither LangGraph config references it.
- Bot sessions live in memory, so a bot restart makes users send the invite code again.
