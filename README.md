# codex-proxy-login

Configure the local **Codex CLI** to log in with a **ChatGPT account (OAuth)** — so the
plugin marketplace, remote connections, and Codex Mobile keep working — while routing
model traffic through an **OpenAI-compatible gateway** you operate or are authorized to
use (self-hosted relay / LiteLLM, Azure OpenAI, or a corporate egress proxy).

> ⚠️ **Codex CLI only** (not Claude Code). This is a configuration recipe for `~/.codex/`.

## Why

Codex forces a trade-off between its two login modes:

| login mode | marketplace / remote / Codex Mobile | custom OpenAI-compatible endpoint |
|---|---|---|
| `auth_mode: apikey`  | ❌ disabled | ✅ |
| `auth_mode: chatgpt` | ✅ | ❌ (pinned to OpenAI by default) |

If you want the ChatGPT-login platform features **and** want model traffic to go through
your own gateway, you need both at once. This skill documents the working configuration
and the gotchas that each cost a debugging round-trip.

## Install (Codex)

```bash
mkdir -p ~/.codex/skills/codex-proxy-login
cp -R SKILL.md scripts agents ~/.codex/skills/codex-proxy-login/
```

Then ask Codex to use the **codex-proxy-login** skill, or follow [`SKILL.md`](./SKILL.md) by hand.

## Verify

```bash
sh scripts/check-codex-proxy.sh   # presence check only; prints no secret values
```

## Scope & compliance

This documents a local client configuration for gateways you operate or are authorized to
use. Follow the terms of service of OpenAI and of any gateway/provider you connect to. All
examples use placeholders — never commit real keys, tokens, hosts, or local paths.

## License

[MIT](./LICENSE) © skyswordw
