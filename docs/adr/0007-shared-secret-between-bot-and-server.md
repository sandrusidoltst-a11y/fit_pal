# ADR-0007: Shared secret between the bot and the LangGraph server

- **Status**: Accepted 2026-12-27 (records a decision made 2026-03-23)
- **Area**: auth, deploy
- **Deciders**: Dolev (with Claude as discussion partner)

## Context

The LangGraph server was built to validate each user's Supabase JWT through a custom auth handler (`@auth.authenticate`). On the first Railway deployment the server crashed at startup, because self-hosting with custom auth requires an enterprise license. Removing the handler let the server start, but left requests unverified.

The Telegram bot is the server's only client, and the server has no public URL.

## Decision

The bot sends a shared secret in the `X-Internal-Token` header, and a middleware on the server rejects any request without it. The only exception is the `/ok` health check, which Railway needs. The bot passes `user_id` in the request context instead of a user JWT.

The middleware is registered through LangGraph's `http.app` setting, which does not need a license. The original handler stays in `src/security/auth.py`, unused in production.

## Alternatives considered

- **Keep the custom auth handler.** Rejected because it requires an enterprise license when self-hosting.
- **Remove auth and rely on Railway's private network.** Rejected because any service on that network could call the server unverified.

## Consequences

### What this makes easier

- The server runs on the free self-hosted plan.
- The bot no longer stores or refreshes user tokens.

### What this makes harder

- The server cannot verify which user a request is for. It trusts the `user_id` the bot sends, so the bot is responsible for getting it right.
- The secret gives access on behalf of every user, so a leak affects all of them.

### What we are committing to

- The server stays off the public internet.
- `INTERNAL_API_SECRET` has the same value on both services and is rotated on both together.

## Revisit trigger

Reopen this when a client other than the bot needs to call the LangGraph server, when the server needs a public URL, or when we move to a plan that includes custom auth.

## Related

- ADR-0001 (user isolation in the service layer)
- `docs/plans/remove-auth-pass-user-id-via-config.md`
- `src/security/internal_auth_middleware.py`, `src/security/webapp.py`, `bot/gateway.py`, `langgraph.production.json`
