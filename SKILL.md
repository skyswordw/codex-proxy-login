---
name: codex-proxy-login
description: Use when configuring the local Codex CLI to authenticate with a ChatGPT account (OAuth) — so the plugin marketplace, remote connections, and Codex Mobile stay usable — while routing model traffic through an OpenAI-compatible gateway you operate or are authorized to use (self-hosted relay/LiteLLM, Azure OpenAI, or a corporate egress proxy). Covers the login-first ordering, the experimental_bearer_token requirement, and recovering after Codex rewrites config.toml.
---

# Codex Proxy Login

> **Scope.** This documents a local Codex client configuration for OpenAI-compatible
> gateways you operate or are authorized to use. Follow the terms of service of OpenAI
> and of any gateway/provider you connect to. Use placeholders — never commit real keys,
> tokens, hosts, or local paths.

## What This Solves

Codex's two login modes force a trade-off:

- Pure API-key login (`auth_mode: apikey`) lets Codex talk to a custom
  OpenAI-compatible endpoint, but disables the plugin marketplace, remote
  connections, and Codex Mobile.
- ChatGPT login (`auth_mode: chatgpt`) unlocks all of those, but by default sends
  model traffic to OpenAI's own endpoint.

If you run (or are authorized to use) an OpenAI-compatible gateway — a self-hosted
relay/LiteLLM, Azure OpenAI, or a corporate egress proxy — and you also want the
ChatGPT-login-only platform features, you need both at once: log in with a ChatGPT
account to unlock the features, then point model traffic at your gateway using the
gateway's own bearer token. The result: plugins + Codex Mobile work *and* requests
go through your gateway.

## Placeholders

Adapt before running. Never commit real values.

- gateway id: `<provider-id>` (e.g. `mygateway`)
- gateway base URL: `<gateway-base-url>` (must end in `/v1`, e.g. `https://api.example.com/v1`)
- gateway API key: `<gateway-api-key>` (the gateway's own key, in its own key format)
- Codex home: `~/.codex/` (`config.toml`, `auth.json`)

## Critical Ordering — Log In First

`auth_mode: chatgpt` only works if `auth.json` already holds valid OAuth tokens.
A bare API-key `auth.json` has none, so flipping the mode by hand fails.

**Always run login before editing config:**

```bash
codex login        # choose "Sign in with ChatGPT"; opens a browser
# headless/remote host:
codex login --device-auth
```

Login writes `auth.json` to roughly:

```json
{ "auth_mode": "chatgpt", "OPENAI_API_KEY": null, "tokens": { ... }, "last_refresh": "..." }
```

Do **not** hand-edit `auth.json` — login produces the correct shape.

## config.toml — Gateway Provider Block

After login, ensure `~/.codex/config.toml` contains:

```toml
model_provider = "<provider-id>"

[model_providers.<provider-id>]
name = "<provider-id>"
base_url = "<gateway-base-url>"            # MUST end in /v1
experimental_bearer_token = "<gateway-api-key>"
requires_openai_auth = true

[features]
remote_connections = true
remote_control = true
```

## Gotchas (Each One Cost a Round-Trip)

1. **`requires_openai_auth = true` alone → `401 INVALID_API_KEY`.**
   Without `experimental_bearer_token`, Codex forwards the ChatGPT OAuth token as
   the Bearer credential, which the gateway rejects. The gateway needs *its own* key,
   supplied via `experimental_bearer_token`. Keep `requires_openai_auth = true`
   so Codex still injects the OpenAI-style auth headers the gateway expects.

2. **`base_url` must include `/v1`.** A bare host (no `/v1`) yields 401/404 from
   most gateways. The error URL (e.g. `.../responses`) tells you which path Codex hit.

3. **Do not add `wire_api = "responses"` unless the gateway requires it.** The
   working setup omits it; adding it changed behavior and produced auth errors on
   at least one gateway.

4. **`codex login` rewrites `config.toml` and drops custom lines.** After every
   login the `model_provider`, the `[model_providers.*]` block, and
   `remote_control` are frequently gone. **Re-verify and re-add after each login.**

5. **OAuth access tokens expire (~10 days).** When Codex shows "logged out" or
   reverts to ChatGPT-quota billing, the token lapsed — re-run `codex login`, then
   re-check config (see gotcha 4).

6. **Config switchers (cc-switch and similar):** keep the Codex entry on the
   official ChatGPT provider. The gateway routing lives in `config.toml`, not in the
   switcher — do not switch providers there.

## Verify

```bash
sh scripts/check-codex-proxy.sh        # reports any missing keys; prints no secret values
```

Or manually confirm presence (not values) of the required keys:

```bash
grep -nE 'model_provider|experimental_bearer_token|requires_openai_auth|remote_connections|remote_control' ~/.codex/config.toml
```

`auth.json` should show `auth_mode": "chatgpt"`, `OPENAI_API_KEY` null, and a
non-empty `tokens` object with a recent `last_refresh`.

Then restart Codex and confirm the plugin marketplace loads and a model turn
succeeds through your gateway.

## Recovery Checklist

After a "logged out" or quota-reverted symptom:

1. `codex login` (ChatGPT).
2. Run the verify step — re-add any dropped provider/features lines.
3. Confirm `auth.json` has fresh tokens and `OPENAI_API_KEY: null`.
4. Restart Codex; test one turn.
