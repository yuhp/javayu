---
title: "opencode-models-discovery 2.7.0: Expanded Metadata Formats, Enterprise Auth, and Runtime Stability"
description: "From v2.0.0 to v2.7.0, opencode-models-discovery grew to 17 built-in metadata formats, added native OpenCode V2 OIDC and dynamic OAuth support, and improved distribution speed, error visibility, and multi-workspace runtime stability."
publishedAt: 2026-12-25
lang: en
tags:
  - OpenCode
  - LLM
  - Local models
  - Open source
cover:
  src: /images/posts/opencode-models-discovery-2-7/cover.png
  thumbnail: /images/posts/opencode-models-discovery-2-7/cover-thumb.png
  alt: Architectural overview of opencode-models-discovery v2.7.0 showing 17 metadata formats and enterprise OIDC/OAuth credentials flowing through the plugin into OpenCode V2 with model aliases, SSO support, multi-workspace stability, and zero-dependency bundling.
translationSlug: opencode-models-discovery-2-7
---

A little over two months ago, [`opencode-models-discovery` v2.0.0](/en/posts/opencode-models-discovery-v2-release/) shipped with a native architecture for OpenCode V2: credentials moved to the host `Integration API`, caches and model overrides moved into host-managed `Storage`, and the interactive console decoupled from the server over typed RPC.

Between `v2.0.0` and today's `v2.7.0` release, the plugin went through seven minor releases. The changes across these versions can be grouped into four main themes: **expanded metadata enrichment**, **enterprise SSO authentication**, **runtime stability alongside host upgrades**, and **faster distribution and day-to-day operations**.

## 1. Metadata Enrichment: Growing from 9 to 17 Formats

The plugin keeps the same opt-in boundary established in `1.x`: base discovery reads a standard model-list endpoint, and provider-specific capabilities—context windows, output limits, modalities, tool calling, reasoning tiers, and pricing—are mapped only when `modelInfoFormat` is explicitly configured for that provider.

Building on the nine formats supported in `v2.0.0` (`aiproxy`, `bifrost`, `litellm`, `llama-swap`, `lmstudio`, `models.dev`, `omniroute`, `openrouter`, and `vllm`), versions `v2.1.0` through `v2.7.0` added **eight** new formats driven by real community setups, bringing the total to **17**:

- **Local inference engines**:
  - `ollama` (`v2.1.0`): Queries Ollama's native `POST /api/show` endpoint with bounded concurrency to populate context lengths and model capabilities.
  - `localai` (`v2.4.0`): Reads `/v1/models/capabilities` to map `context_size`, input/output modalities, and `chat`, `vision`, `tools`, and `thinking` flags.
  - `rapid-mlx` (`v2.7.0`): Reads inline `max_model_len`, multimodal flags, and reasoning capabilities from Rapid-MLX on Apple Silicon, skipping entries without the `text` capability (such as embeddings, Whisper, TTS, or rerankers) by default.
- **Gateways and proxies**:
  - `gproxy` (`v2.4.0`): Reads inline limits, modalities, tool parameters, and reasoning levels first, with an optional single-request catalog supplement via `modelInfoEndpoint`.
  - `litellm-inline` (`v2.4.0`): Combines inline `/v1/models` `mode` and token limits with capability flags from `/v1/model/info`, leaving existing `litellm` setups unchanged.
  - `cliproxyapi` (`v2.5.0`): Pairs `models.dev` enrichment with an optional same-origin `client_version` Codex catalog request for limits and reasoning levels while blocking cross-origin redirects to protect credentials.
  - `otari` (`v2.6.0`): Extracts inline context/output limits, base and cache pricing, and reasoning variants without extra HTTP requests, while skipping `private_only` entries.
  - `gomodel` (`v2.7.0`): Parses inline `metadata` blocks for limits, capabilities, pricing, and chat-mode filtering.

Alongside the new formats, metadata matching and assembly received several practical refinements:

- **`modelInfoAliases` for renamed gateway models (`v2.4.0`)**: When a gateway exposes models under custom or plan-specific IDs that do not match public catalog names, `modelInfoAliases` maps them directly to canonical `models.dev` keys:

  ```json
  {
    "modelsDiscovery": {
      "enabled": true,
      "modelInfoFormat": "models.dev",
      "modelInfoAliases": {
        "k3.1-pro": "moonshotai/kimi-k3.1-pro",
        "kimi-for-coding": "moonshotai/kimi-k2.8-preview"
      }
    }
  }
  ```

- **Provider-advertised limits and reasoning fidelity**: Inline limits reported by a provider now take precedence over static `models.dev` values (`v2.2.0`); declared and custom reasoning-effort tiers from `models.dev` are preserved and cached (`v2.3.0`); and OpenCode V2 discovery no longer forces `compatibility.reasoningField`, allowing gateways' structured reasoning fields and signatures to replay unchanged across multi-turn tool calls (`v2.4.0`).
- **Matching and naming polish**: Dotted `:tag` suffixes such as `:1.5b` are stripped cleanly before `models.dev` lookups (`v2.5.0`); `smartModelName` now formats the final `/` segment of nested gateway IDs like `openrouter/moonshotai/kimi-k2.6` (`v2.5.0`); and V2 cache hits reapply inline parsers using current discovery options (`v2.4.2`).

## 2. Enterprise SSO: Native OIDC `identity` and Dynamic OAuth

`v2.0.0` connected static API keys managed through `/connect`. In enterprise environments, however, shared LLM gateways frequently authenticate through organization-wide OIDC single sign-on or short-lived OAuth tokens.

Starting in **OpenCode `v2.6.0`**, the host introduced and enabled top-level `identities` (company sign-in via OIDC) by default (with `/connect` OIDC sign-in status graduating out of experimental in `v2.6.7`). Building on that host capability, `opencode-models-discovery` `v2.7.0` adds first-class support for top-level OIDC `identities` (`providers.<id>.identity`) and dynamic OAuth connections:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "opencode-models-discovery@2.7.0"
  ],
  "identities": {
    "company-sso": {
      "type": "oidc",
      "name": "Company SSO",
      "issuer": "https://id.example.com",
      "client_id": "example-client-id",
      "scope": "openid email profile offline_access",
      "token": "id"
    }
  },
  "providers": {
    "gateway-sso": {
      "name": "Enterprise Gateway",
      "package": "@opencode/ai/providers/openai-compatible",
      "identity": "company-sso",
      "settings": {
        "baseURL": "https://gateway.example.com/v1",
        "modelsDiscovery": {
          "enabled": true,
          "modelInfoFormat": "litellm",
          "identityToken": "id"
        }
      }
    }
  }
}
```

Key security and lifecycle guarantees include:

- **Ephemeral dynamic tokens**: Short-lived OAuth and OIDC tokens are used in memory for discovery requests only and are **never** frozen into `Provider.Info.headers.authorization`, preventing stale tokens from lingering after background renewals.
- **ID-token gateways and exclusive SSO flows**: Setting `identityToken: "id"` supports enterprise gateways (such as internal LiteLLM deployments) that validate OIDC `id_token`s. Providers backed by `identity` preserve OpenCode's native SSO `/connect` flow without injecting a manual `"API key"` prompt, and fail closed when signed out or invalidated rather than falling back to static keys.
- **Account-scoped caching and same-origin headers**: V2 cache keys incorporate `authIdentity` and `connectionID` (routine token renewals hit the cache, while switching accounts invalidates it), and `Authorization` headers are restricted to endpoints sharing the provider's origin.

## 3. Runtime Stability Alongside OpenCode V2 Host Evolution

As OpenCode V2 progressed from `2.0` to `2.6+`, changes in how the host forwards provider settings and manages multi-project servers surfaced two subtle runtime behaviors, both resolved in `v2.6` and `v2.7`:

- **Stripping `settings.modelsDiscovery` from outgoing model requests (`v2.6.0`–`v2.6.1`)**  
  Starting in OpenCode `v2.6.0`, unrecognized keys under `providers.<id>.settings` are forwarded directly into Chat Completions and Responses request bodies, causing strict gateways to reject requests with `HTTP 400` (`Unsupported parameter: modelsDiscovery`). The V2 plugin now captures `modelsDiscovery` options in private memory and strips the key from runtime `settings` through a post-config `provider.transform`—and automatically re-appends that filter after partial plugin reloads while keeping existing model inventories intact.

- **Eliminating multi-workspace startup reload storms (`v2.7.0`)**  
  When an OpenCode V2 server hosted many open project locations simultaneously, cross-location event broadcasts and repeated `provider.reload()` calls could create $O(N^2)$ refresh amplification during startup—even in workspaces where model discovery was not configured. `v2.7.0` filters events by workspace `location`, subscribes exclusively to six relevant lifecycle event types at the host bus (filtering out high-frequency `session.*`, `filesystem.*`, and `pty.*` traffic), and skips no-op catalog reloads, reducing cross-workspace discovery overhead to zero.

(We will unpack the underlying OpenCode V2 state rebuild ordering and event bus mechanics behind both fixes in dedicated plugin-architecture follow-up notes.)

## 4. Zero-Dependency Distribution, Catalog Pruning, and Error Visibility

Several updates between `v2.2.0` and `v2.7.0` also focused on installation speed, catalog hygiene, and troubleshooting clarity:

- **Self-contained zero-dependency bundle (`v2.2.0`)**: The OpenCode plugin SDK is now bundled directly into the compiled runtime at build time, and release tarballs omit source maps (while shipping generated and verified `THIRD-PARTY-NOTICES.md` files). Installing the published package no longer unpacks roughly 30,000 dependency files into the plugin cache, substantially improving install times—especially on systems where antivirus software scans every unpacked file.
- **Configurable catalog pruning with `pruneMissing` (`v2.2.0`)**: Enabling `pruneMissing: true` in OpenCode V2 removes catalog models that a provider's models endpoint no longer lists. An empty-inventory guard preserves existing models whenever filtering or a transient response yields zero entries.
- **Visible authentication and discovery errors (`v2.3.0`)**: HTTP 401/403 responses and discovery errors no longer fail silently. OpenCode V2 now surfaces TUI error toasts (with `/connect` guidance for auth failures), `[Auth Error]` badges in `/models-discovery-console`, and structured per-provider failure details in the `models_discovery_status` and `models_discovery_refresh` agent tools.

## Upgrading

Update the plugin version in your OpenCode V2 `opencode.json` to `2.7.0` (if an older build remains cached locally, restart the OpenCode service or refresh the plugin package cache):

```json
{
  "plugins": [
    "opencode-models-discovery@2.7.0"
  ]
}
```

Existing OpenCode V1 configurations remain supported through the legacy V1 adapter included in the same package.

Full configuration documentation, details on all 17 metadata formats, and community provider examples are available on [GitHub](https://github.com/yuhp/opencode-models-discovery) and [npm](https://www.npmjs.com/package/opencode-models-discovery). Thank you to everyone who reported issues, shared provider configurations, and contributed pull requests across these releases.
