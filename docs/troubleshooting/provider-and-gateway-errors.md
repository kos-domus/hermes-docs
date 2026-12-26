---
title: Provider and Gateway Errors
slug: provider-and-gateway-errors
category: troubleshooting
tags:
- troubleshooting
- providers
- gemini
- openrouter
- zai
- systemd
- gateway
- mcp
- codex
sources:
- sessions/2026-05-25-hermes-provider-chain-v4-sub-oauth-capture-fix.md
- sessions/2026-05-26-mcp-fleet-propagation-sentry-oauth-3-profile-timeout-patch.md
- sessions/2026-05-27-hermes-pull-105-commits-codex-fix-tts-cornelia.md
- sessions/2026-05-27-skill-consolidation-codex-root-cause-master-prompt-review.md
- sessions/2026-06-04-selfimprove-fleet-learner-tier1-fabric-spike.md
- sessions/2026-06-09-fleet-outage-codex401-gws-reauth.md
- sessions/2026-11-10-rotazione-chiavi-rete-e-memoria-fetta-1.md
- sessions/2026-12-25-glm-5-3-medium-rejected-and-executor-read-confinement.md
last_updated: '2026-12-26'
version: 7
hermes_version_min: 0.14.0
---
# Provider and Gateway Errors

This page collects exact errors and fixes from a Hermes runtime investigation involving scheduled jobs, provider fallback behavior, and profile gateway path resolution.

## Codex `NoneType` stream crash and no-first-byte timeouts

Codex `gpt-5.5` failures split into two patterns:

- `TypeError: 'NoneType' object is not iterable` was fixed upstream by changing how Hermes consumes Codex response streams. Update Hermes and restart gateways.
- `no first byte after 45s` can still occur intermittently when the ChatGPT Codex backend silently rejects or gates a request. Keep the fallback chain healthy.

See [Codex gpt-5.5 Errors](codex-gpt55-errors.md) for the full diagnostic flow.

## Codex `HTTP 401 token_expired` does not fail over

Exact observed errors:

```text
HTTP 401 token_expired
Fallback to google-gemini-cli failed: provider not configured
```

### Cause

The primary `openai-codex` OAuth access token expired and refresh failed in a scheduled runtime context. In Hermes Agent `0.14.0`, auth errors such as `401` were not observed to trigger fallback; fallback handled rate limits, overload, and connection failures instead.

This can create a cascade: every scheduled job retries the primary provider, while downstream delivery or upload errors look like independent failures. Verify the provider outage first before treating every secondary error as a separate root cause.

### Fix

```bash
hermes auth list
hermes auth status openai-codex
hermes auth add openai-codex --type oauth --no-browser --manual-paste
```

If the OAuth state is stuck, reset and retry:

```bash
hermes auth reset openai-codex
hermes auth add openai-codex --type oauth --no-browser --manual-paste
```

See [Codex gpt-5.5 Errors](codex-gpt55-errors.md) for the full Pattern C flow.

## `Gemini HTTP 400: Function call is missing a thought_signature`

Exact observed error:

```text
Gemini HTTP 400: Function call is missing a thought_signature in functionCall parts. Additional data, function call default_api:skill_view, position 2
```

### Cause

Gemini 3.x tightened validation around `thought_signature` fields for multi-function-call histories. The source investigation found that the documented sentinel bypass was not enough for the parallel/multiple function-call case.

### Fix

Use `gemini-2.5-flash` instead of Gemini 3.x in the fallback chain until the adapter behavior is verified for the newer model family.

```yaml
fallback_providers:
- provider: google-gemini-cli
  model: gemini-2.5-flash
```

## `Gemini HTTP 429 RESOURCE_EXHAUSTED`

Exact observed error:

```text
Gemini HTTP 429 RESOURCE_EXHAUSTED, paid_tier_input_token_count limit 2000000, retry in 10.7s
```

### Cause

The workload saturated a paid-tier input-token rate limit. In the source session this happened because the primary provider was failing and Gemini became the hot fallback path.

### Fix

Do not make Gemini the only practical fallback. Use a broader provider chain so traffic can continue through additional providers:

```yaml
fallback_providers:
- provider: google-gemini-cli
  model: gemini-2.5-flash
- provider: zai-coding
  model: glm-5.1
- provider: anthropic
  model: claude-sonnet-4-7
- provider: openrouter
  model: z-ai/glm-4.5-air:free
```

## `OpenRouter HTTP 402` max-token preauthorization

Exact observed error:

```text
You requested up to 65536 tokens, but can only afford 60042. Add more credits
```

### Cause

OpenRouter can pre-authorize against the maximum requested output tokens. A request with a large `max_tokens` can fail even when average usage would be inexpensive.

### Fix

For subscription-first setups, move the primary model to an OAuth-backed provider such as `openai-codex`, and keep OpenRouter as a lower-priority fallback.

```yaml
model:
  default: gpt-5.5
  provider: openai-codex
```

If you intentionally want OpenRouter primary, reduce requested max output tokens or add credits.

## `Z.AI 1113 Insufficient balance`

Exact observed error:

```text
1113 Insufficient balance
```

### Cause

The request used the Z.AI pay-as-you-go endpoint while the account had Z.AI Coding Pro subscription access.

### Fix

Configure a user-defined provider pointed at the Coding Pro endpoint:

```yaml
providers:
  zai-coding:
    name: Z.AI Coding Pro
    base_url: https://api.z.ai/api/coding/paas/v4
    key_env: ZAI_API_KEY
    default_model: glm-5.1
```

### A fresh key can still fail: API keys and Coding Plan keys are separate

Since **2026-10-16**, Z.AI issues API keys and Coding Plan keys from **different pages**. A key
created under "API Keys" returns `200` on the normal API endpoint but fails on the Coding Plan
endpoint with:

```text
HTTP 429 — Insufficient balance   (on api/coding/paas/v4)
```

This makes a key rotation look like a billing problem. The old key keeps working on both, so the
split is silent until the old key is revoked.

### Fix

- Create the rotation key from the **Coding Plan page**, not the "API Keys" page.
- Smoke-test before rendering it into any environment: a request to
  `coding/paas/v4/chat/completions` must return `200` with the new key.
- Only then revoke the old key and confirm rejection (see
  [Secrets Vault Integration](../guides/secrets-vault-integration.md) for the full fleet rotation
  checklist).

## `GLM 5.3 HTTP 400 (code 1210)` — `reasoning_effort: medium` rejected server-side

Exact observed errors:

```text
HTTP 400 ... This model always engages in thinking and cannot be disabled; please use low, high, or max
Fallback activated: glm-5.3 → glm-5.2
```

### Cause

Z.ai stopped accepting `reasoning_effort: medium` on the GLM 5.3 Coding Plan endpoint
(`api.z.ai/api/coding/paas/v4`) with HTTP 400 code 1210. This is a **service-side change, not an
installation problem**: the same configuration worked hours earlier the same day, and the client-side
list `GLM53_EFFORTS` in `agent/reasoning_effort.py` still contains `medium` on upstream `main`
(updating Hermes does not help). Live probe confirms: `low` and `high` answer with `glm-5.3`,
`medium` returns 400 and triggers the fallback.

Two symptom variants depending on configuration:

- With a fallback provider configured: every turn silently downgrades to `glm-5.2` (the first sign is
  a fallback on every single turn).
- With `fallback_providers: []`: the same error is invisible as a fallback — the turn simply fails.

The general lesson: a value accepted and "verified live" in a past version can be dropped by the
provider without notice; the first symptom is a per-turn fallback (or silent turn failure).

### Fix

Change the effort level to one the endpoint still accepts (`low`, `high`, or `max`) in every affected
profile:

```yaml
agent:
  reasoning_effort: high
```

The gateway hot-reloads configuration — no restart needed. Keep a backup copy of the edited files
before changing a fleet of profiles at once.

### Related caveats from the same incident

- A CLI probe using a mixed flag set can return an unrelated `invalid_params` error; rerun the probe
  with the minimal flag set (`-Q --reasoning -q`) to isolate the real behavior.
- After editing `~/.hermes/config.yaml` and the profile configs, verify each profile with a live
  probe: in the source incident, some specialist profiles' CLI probes timed out waiting for the
  gateway (`_ensure_gateway_session`) before even reaching the model — the config change was applied
  but not verified for those profiles.

## `Gateway network "error storm" + nightly secret-load failures`

Exact observed pattern:

```text
Gateway logging a sustained storm of network errors towards Telegram (hours)
Nightly pipelines degrading: 1Password unreachable → secrets not loaded
```

### Cause

Not a Hermes, Telegram, or vault problem: a **physical network fault**. In the source case a mesh
satellite node had fallen back from Ethernet to Wi-Fi backhaul, degrading the whole uplink for
roughly 16 hours; the gateway errors and the vault-load failures were the same window.

### Diagnosis

Ping multiple distinct devices (router, mesh nodes, internet). **Identical bad latency on devices
that share no component except one link means that shared link is the fault** — e.g. every far
device answering with the same ~170 ms average while near devices stay under 1 ms isolates the
slow segment in one hop.

### Fix

Restore the shared link (in the source case: move every mesh node back to Ethernet). Both the
gateway error storm and the vault-load failures clear without touching Hermes.

## `Hermes AuthError: No Codex credentials stored`

### Cause

The Codex CLI and Hermes do not share OAuth sessions. Running `codex login` does not create Hermes credentials.

### Fix

```bash
hermes auth add openai-codex --type oauth --no-browser --manual-paste
```

## `File not found: .../procedures/capture-protocol.md`

Exact observed log pattern:

```text
Tool read_file returned error: "File not found:
/home/kos/.hermes/hermes-agent/procedures/capture-protocol.md"
```

### Cause

The profile's `SOUL.md` referenced a procedure with a relative path:

```text
procedures/capture-protocol.md
```

But the systemd unit's `WorkingDirectory` was the Hermes source/runtime directory:

```text
/home/kos/.hermes/hermes-agent/
```

not the profile directory:

```text
/home/kos/.hermes/profiles/mc/
```

Hermes resolved the relative path against the process working directory, so the file lookup failed.

### Fix

Use absolute paths in profile instructions for procedure files:

```text
/home/kos/.hermes/profiles/mc/procedures/capture-protocol.md
```

Add an explicit comment in the profile instructions so future edits do not reintroduce relative paths.

## `Drive auth failed: No credentials found` in a profile HOME

Exact observed error:

```text
Drive auth failed: No credentials found
```

### Cause

A scheduled job ran under a named Hermes profile with a `HOME` override such as:

```text
~/.hermes/profiles/<profile>/home
```

The external Google Workspace CLI had its `client_secret.json` and `.encryption_key` in that HOME, but no `credentials.enc`. Because `credentials.enc` is encrypted with the profile-local `.encryption_key`, copying it from another HOME is unsafe and usually invalid.

### Fix

Re-authenticate the Google Workspace CLI while pointing `HOME` at the profile home:

```bash
HOME=$HOME/.hermes/profiles/<profile>/home \
GOOGLE_WORKSPACE_CLI_KEYRING_BACKEND=file \
gws auth login
```

Then verify that the generated credential is valid with the Google Workspace CLI's normal auth/status command for your installation.

See [Profile-scoped Google Workspace credentials](gws-profile-credentials.md).

## `hermes -z` with `--base-url`

### Cause

The source session attempted to pass a base URL as a chat CLI flag, but that flag was not exposed by `hermes chat`.

### Fix

Use a named provider in `config.yaml` instead of a one-off CLI flag:

```yaml
providers:
  my-provider:
    name: My Provider
    base_url: https://example.invalid/v1
    key_env: MY_PROVIDER_API_KEY
    default_model: my-model
```

## Provider exhaustion cooldown

Observed pattern:

```text
OPENROUTER_API_KEY exhausted (402) (17m 59s left)
```

Hermes may mark exhausted providers with a cooldown. If the condition is temporary, let the cooldown expire. If it is persistent, fix the provider balance or move it lower in the fallback chain.

## `hermes login` removed

`hermes login` is no longer a command (the help text may still mention it). Use:

```bash
hermes auth add <provider> --type oauth
```

For OAuth flows that have gone sideways (state mismatch, abandoned mid-flow), reset before retrying:

```bash
hermes auth reset <provider>
```

For xAI OAuth on a remote SSH session specifically — loopback callback handling, SSH tunnel, `--manual-paste` with the full URL — see [xAI OAuth on Remote SSH Sessions](xai-oauth-remote-session.md).

## Related docs

- [Provider authentication reference](../reference/provider-authentication.md)
- [Provider chain guide](../guides/provider-chain-subscription-oauth.md)
- [MCP errors troubleshooting](mcp-errors.md)
- [OAuth credential separation](../concepts/oauth-credential-separation.md)
- [xAI OAuth on Remote SSH Sessions](xai-oauth-remote-session.md)
