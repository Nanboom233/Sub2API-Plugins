# Mistral Vibe 3.2.0: source and wire protocol audit

Research date: 2026-12-03. Assignment: read-only research for the Sub2API Mistral provider design.

## 1. Decision, source identity, and evidence limits

**A pure Go gateway can reproduce Vibe's native Mistral inference request without a `vibe-acp` subprocess.**
The inspected native Mistral path uses ordinary bearer authentication, JSON, and HTTP or SSE.
It contains no mandatory Vibe-only signature, embedded private attestation key, or fixed client certificate.

**The public evidence does not disclose the complete hosted server classifier.**
Two independent projects report Vibe-budget attribution after December 1 when they add `metadata.call_source = "vibe_code"`.
Neither project publishes a complete acceptance matrix for arbitrary tools and arbitrary system prompts.
The pool cutoff and Pi ADR-0002 do not establish a server-side tool-name or system-prefix check.
Section 6 gives the exact evidence and its limits.

For this stateless gateway, prefer a native Go HTTP transport on technical grounds.
Keep an ACP option when users need the actual Mistral agent or the integration path named in Mistral's announcement.
Do not remove that option based only on a successful attributed HTTP response.
Budget behavior, product policy, and implementation cost are separate inputs to that decision.

### 1.1 Pinned material

| ID | Material | Inspected identity |
| --- | --- | --- |
| V | Official Vibe source | `mistralai/mistral-vibe@4f1f29beb9586757b1015728913f842bfb1f9def`, tag `v3.2.0` |
| V main | Official main branch | Same commit as V. No newer main commit existed at inspection |
| S | Python SDK | PyPI wheel `mistralai==3.5.0` |
| H | Effective Mistral HTTP dependencies | V lock pins `httpx2==2.16.0` and `httpcore2==2.16.0` |
| D | Meltartica direct adapter | `22b7391df89882d256ebeedb939318ee31610337` |
| P | DSH pool bundle | `e809291bd4fe28500a02361a8f484a17bec04b00`, pool package `0.5.1` |
| B | Pi bridge main | `2b13a0a2d78e7820212425e6056b74a10542e2d0` |
| B npm | Published Pi bridge package | `@anierbeck/pi-mistral-bridge@0.1.4`, registry gitHead `dda295ef91b7570117c6955edeb095815055964f` |
| B PR30 | Open, unmerged Pi experiment | `a07076e1a27a7d4c352bdd2a6e9a08aedffbcf34` |
| G | Classic298 gateway | `87975f50fd6f60cb62d3056928c034c1669b82c5` |

V's commit time is `2026-12-01T11:26:52+01:00`.
The audit read both V and main. Their source is identical.
The SDK pin matters. Findings about another SDK release do not establish the 3.5.0 wire behavior.
Sources: [V commit](https://github.com/mistralai/mistral-vibe/commit/4f1f29beb9586757b1015728913f842bfb1f9def), [V release](https://github.com/mistralai/mistral-vibe/releases/tag/v3.2.0), [SDK package](https://pypi.org/project/mistralai/3.5.0/).

### 1.2 Citation convention and method

`V:path:line` means that exact file and line in the pinned V commit.
`R/` abbreviates `harness/runtimes/python/python/mistralai_vibe_local_harness/` inside V.
`S:` means a path under the `mistralai/` package inside the downloaded SDK wheel.
`H:` means a file in the locked HTTP dependency source.
Community citations use their pinned commits, not moving main links.

The audit combined semantic discovery, complete network-client searches, source reads, commit history, package inspection, and offline packet capture.
The SDK packet capture used a synthetic credential and a local server.
No real Mistral inference request ran. No user credential was read.
The report distinguishes source facts, observed local packets, public experiment reports, and unknown server behavior.

An arbitrary configured MCP server, plugin, shell command, or provider can reach arbitrary URLs.
Their URL templates and transport boundaries are enumerable. Every URL those programs might choose is not enumerable.
The master inventory uses templates for those open destinations.
Private Mistral server code and unpublished checks remain outside the available source.

### 1.3 Corrections to the assignment's premises

| Premise | Source-supported correction |
| --- | --- |
| The effective inference library is `httpx.AsyncClient` | It is `httpx2.AsyncClient` in the pinned native Mistral adapter |
| `Mistral(..., user_agent=...)` sets the final UA | SDK 3.5.0 has no such constructor parameter. Vibe adds a request header |
| Vibe only sends `run_typescript` | Core supports direct functions, programmatic functions, and both exposures |
| ACP alone forces MCP through TypeScript | The shared local runtime assigns MCP and connectors programmatic exposure on all surfaces |
| No mTLS support exists anywhere | Optional user-configured client certificates exist. Public Mistral defaults do not require one |
| No HMAC exists anywhere | The generic AWS Bedrock adapter implements AWS SigV4 HMAC. Native Mistral chat does not use it |
| The pool added its cutoff after a December 1 failure | The cutoff first appeared on November 27, before the announced change |
| `/responses` inherently prevents Vibe attribution | Classic298 reports attributed Responses calls billed Vibe on December 1 |
| Three curl commands prove every server rule | They can test one before/request/after candidate, with delayed billing caveats |
| Go needs zero memory and takes zero time | It removes the external runtime and local bridge work. Go still uses memory and time |

## 2. Complete outbound network inventory

Source: `mistralai/mistral-vibe`, commit `4f1f29beb9586757b1015728913f842bfb1f9def`.
The audit verified that `origin/main` has the same commit. There is no newer-main delta in this checkout.

All source paths below refer to this commit. The permanent source prefix is:
`https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/`.
Append the source path and `#L<line>` to resolve each citation.

`R/vibe/` uses the runtime path abbreviation defined in Section 1.
`API` means the configured Mistral API server, normally `https://api.mistral.ai`.
`API_BASE` normally means `https://api.mistral.ai/v1`.
`CHAT` means `vibe_base_url`, normally `https://chat.mistral.ai`.
`CONSOLE` normally means `https://console.mistral.ai`.
The configured URLs can differ. Therefore, a complete destination inventory needs URL templates, not only fixed hostnames.

### Findings that change the architecture decision

The native Mistral completion path uses public HTTP and the generated Mistral SDK. It has no Vibe-specific request signature or client attestation.
The Rust harness core does not own an HTTP or WebSocket client. The Python runtime executes its completion and MCP actions.
The Rust terminal client has separate network clients for sign-in, updates, voice, and crash reports.

Two absolute claims in the research brief require correction:

- The repository contains an AWS SigV4 HMAC signer. It serves the optional Bedrock provider, not native Mistral chat.
- The repository supports optional user-configured mTLS client certificates. Public Mistral defaults have no bundled client identity certificate.

The relevant sources are [the SigV4 signer](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/_sigv4.py#L36), [Bedrock signing](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/generic/_bedrock.py#L170), and [configured mTLS](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/config/vibe_schema.py#L1710).

### Master endpoint table

`Platform credential` means an API-key bearer or an allowed OIDC credential snapshot.
OIDC platform calls use an ID token and tenant headers. The OIDC UserInfo probe uses the access token.
These are separate credential paths.

| Method and destination | Purpose and condition | Auth, payload, response, and source |
| --- | --- | --- |
| `POST API/v1/chat/completions` | Native Mistral main, compaction, subagent, vision-description, and utility completions | JSON request and JSON/SSE response. API-key bearer or resolved platform headers. `R/vibe/adapters/mistral.py:132-252`. |
| `POST API/v1/chat/completions` | Fast-model availability probe | `messages=[{"role":"user","content":"ping"}]`, temperature `0`, maximum output `1`, `secondary_call` metadata. It is a real completion, not `/models`. `vibe/core/llm/model_probe.py:57-58,273-312`. |
| `GET API/v1/models/{percent-encoded model}` | Model capability lookup during completion-profile construction | Bearer API key plus provider headers, or resolved credential headers at the host seam. Reads `name`, `max_context_length`, and `capabilities`. Three-second lookup bound. `R/vibe/completion_profile/catalogue.py:37,88-90,125-150`. Caller: `vibe/app_server/_completion_facts.py:72-86,423-442`. |
| `GET API_BASE/model-catalog?surface=vibe-code` | Dynamic Vibe model catalogue | Platform credential. Five-second per-phase timeout and five-second caller wait cap. Thirty-day catalogue cache TTL. `vibe/core/model_catalog/_constants.py:5-30`, `client.py:40-83`. |
| `GET API/v1/users/me` | User identity for account views and experiment identity | Platform credential. Returns identity, email/name, workspace, and organization. `vibe/core/identity.py:15,25-33,54-85`. |
| `GET API/v1/users/me/workspaces?limit=100&offset=N` | OIDC organization/workspace discovery | ID-token bearer, without tenant headers. One resolver caps ten pages and thirty seconds. `vibe/setup/auth/_oidc_tenant.py:28-33,90-115`. Legacy marker resolver also has this route: `_oidc_runtime.py:256-280`. |
| `POST CONSOLE/api/vibe/sign-in` | Browser API-key sign-in process creation | No API-key bearer. JSON `code_challenge`, `code_challenge_method:"S256"`. Response: `process_id`, `sign_in_url`, `poll_url`, `expires_at`. `vibe/setup/auth/http_browser_sign_in_gateway.py:24-28,83-131`. |
| `GET <server-returned poll_url>` | Browser sign-in polling | URL origin and base path must match the configured sign-in API. Response status: `pending`, `completed`, `expired`, `denied`, or `error`. Optional `exchange_token`, `message`. HTTP 410 means expired. `http_browser_sign_in_gateway.py:159-193,245-299`. |
| `POST CONSOLE/api/vibe/sign-in/{process_id}/exchange` | Exchange browser authorization for an API key | JSON `exchange_token`, `code_verifier`. Reads `api_key`. No secret embedded client signature. `http_browser_sign_in_gateway.py:195-232`. |
| Browser navigation to `<server-returned sign_in_url>` | Human consent and workspace selection | Vibe validates the browser URL against the configured browser origin. The browser owns subsequent web requests. `http_browser_sign_in_gateway.py:114-129`. |
| `GET CONSOLE/api/vibe/whoami` | API-key account/plan/tenant context | API-key platform credential. `vibe/setup/auth/whoami.py:43,123-158`. |
| `GET CONSOLE/api/vibe/account-context` | OIDC account/plan/tenant context | User-token platform credential. The path differs from API-key `whoami`. `whoami.py:44,131-158`. |
| `GET <issuer>/.well-known/openid-configuration` | Optional CLI OIDC discovery | Default issuer `https://auth.mistral.ai`. No token. Rejects a mismatched issuer. Reads authorization, token, JWKS, UserInfo, and revocation endpoints. `vibe/setup/auth/_oidc_config.py:33-46`, `_oidc_client.py:21-30,75-97`. |
| Browser navigation to `<discovery.authorization_endpoint>` | Optional CLI OIDC authorization-code login | Public client. `response_type=code`, client ID, redirect URI, scope, state, nonce, PKCE S256, optional audience. `vibe/setup/auth/_oidc_client.py:49-73`, `_oidc_service.py:173-214`. |
| `POST <discovery.token_endpoint>` | OIDC code exchange and refresh | Authlib public-client form request. No client secret. Code flow carries authorization response and code verifier. Refresh carries refresh token and omits scope override. `_oidc_client.py:62-73`, `_oidc_service.py:207-215,373-392`. |
| `GET <discovery.jwks_uri>` | ID-token signature validation | No token. Supports advertised RSA/EC signature algorithms in a fixed allowlist. Checks issuer, audience, nonce, expiration, and subject. `_oidc_client.py:155-199`. |
| `GET <discovery.userinfo_endpoint>` | Explicit OIDC probe | Access-token bearer, not the inference ID token. Endpoint must share the issuer origin. `_oidc_client.py:93-97`, `_oidc_service.py:407-427`, `_oidc_platform_credentials.py:60-75`. |
| `POST <discovery.revocation_endpoint>` | Best-effort OIDC logout | RFC 7009 form with refresh token and `token_type_hint=refresh_token`. Same issuer origin required. Five-second overall revoke bound. `_oidc_client.py:104-127`, `_oidc_service.py:42,278-317`. |
| `GET CHAT/api/v1/code/managed-config` | Admin-managed TOML config | Platform credential. Response `state`, optional `toml`. Enabled means `state=="enabled"` and nonempty TOML. Timeout two seconds, up to three attempts. `vibe/core/config/admin_config.py:14-22,34-44,68-115`. |
| `GET API/v1/billing/subscription` | Plan and Vibe paid-overage flag | Platform credential through `MistralPlatformHTTPClient`, three-second timeout. Vibe parses `plan_name`, optional `vibe_payg_enabled`. Extra fields ignored. `vibe/app_server/_billing.py:27-38,72-92`. |
| `GET API/v1/billing/budget` | Vibe monthly budget | Same client and timeout. Optional read. Parses `vibe_budget` with percentage, initial budget, reset time, and paid-overage flag. Permission failure or absent route does not stop account reads. `_billing.py:41-53,72-115`. |
| `GET API/v1/connectors/bootstrap` | Le Chat/Mistral connector catalogue | Query `include_auth_actionable_connectors=true`, repeated built-in connector values, `supports_mcp=true`. Platform credential. `vibe/app_server/connector_catalog.py:1689-1715`. |
| `GET API/v1/connectors/{id or name}/auth_url` | Connector authorization link | Generated SDK `beta.connectors.get_auth_url_async`, with platform credential in per-call headers. Reads `auth_url`. `connector_catalog.py:1718-1746`. Generated path: `S:client/connectors.py:657-658`. |
| `PATCH API/v1/connectors/{id or name}/user/credentials` | Connect a no-auth connector | JSON `name` (default connection), `is_default:true`, `credentials:{"headers":{}}`. Platform credential. Vibe calls `update_credentials_async` with `consumer_scope="user"`. `connector_catalog.py:1749-1776`. The generated request uses PATCH at `S:client/connectors.py:3745-3747`. |
| MCP HTTP methods at `API/v1/connectors-gateway/{encoded connector ID}/mcp` | Execute connector tools | Streamable HTTP JSON-RPC. Platform credential or bearer, configured User-Agent. Startup timeout 30 seconds, tool timeout 300 seconds by default. `R/vibe/_connector_gateway.py:36-58,131-171`. |
| `GET API_BASE/skills` | Optional registry skill listing | Query `pageSize`, optional `pageToken`, selected `fields`. `Accept: application/json`, platform credential, thirty-second timeout. `vibe/core/skills/registry/_client.py:45-65,101-129`. Provider base comes from `_service.py:116-125`. |
| `GET API_BASE/skills/{skill_id}` | Optional skill body/version lookup | Query `version` or `alias`, with version taking precedence. Same auth. `_client.py:89-99`. |
| `GET API_BASE/skills/{skill_id}/versions` | Optional skill version list | Same auth. Reads version records and sorts them newest first. `_client.py:82-87`. |
| `GET CHAT/api/v1/code/plugins` | Optional remote plugin library | Platform credential, ten-second list timeout, fifteen-minute TTL. Disabled unless remote-plugin config enables it. `vibe/core/plugins/remote.py:115-119,484-494,1098`. |
| `PUT CHAT/api/v1/code/plugins/{id}/enabled` | Remote plugin enable/disable | JSON `enabled` boolean, platform credential. `remote.py:1345-1362`. |
| `GET CHAT/api/v1/code/plugins/{id}/versions/{version}/content` | Download remote plugin ZIP | Platform credential. Streamed, sixty-second timeout, 105 MiB compressed cap, 200 MiB unpacked cap. `remote.py:118-125,1507,1525-1565`. |
| Same plugin content URL with `?purpose=preview` | Read a plugin preview | Same auth and download bounds. Preview does not load the plugin. `remote.py:1733-1741`. |
| `POST https://experiments.mistral.services/api/eval/sdk-OE8yJgTXZY6tj` | GrowthBook remote evaluation | Configurable public client key in path. No bearer header added here. JSON `attributes`, `forcedVariations:{}`, `forcedFeatures:[]`, `url:""`. Five-second timeout. `vibe/core/config/models.py:66-71`, `vibe/core/experiments/_constants.py:5-24`, `client.py:31-53`. |
| `POST API/v1/datalake/events` | Analytics, user rating, and feature events | Platform credential, Vibe User-Agent, JSON envelope. Five-second overall credential/send bound. Not a chat prerequisite. `vibe/core/telemetry/send.py:52-53,334-336,374-381,441-500`. |
| `POST API/telemetry/v1/traces` | Optional OTLP trace export | Protobuf OTLP/HTTP from the exporter. Bearer credential when Vibe derives the destination. Explicit custom collector uses caller OTEL auth config. Default off. `vibe/core/tracing.py:33,40-84,87-131`, `vibe/core/config/vibe_schema.py:1316-1336`. |
| `POST <configured otel_endpoint>/v1/traces` | Custom optional OTLP collector | Same exporter. User supplies OTEL auth. `tracing.py:58-66`. |
| DSN-derived Sentry ingestion URL | Crash/error reports | SDK envelope protocol. Python source has `_ACP_SENTRY_DSN=None`. Rust source has `CLI_SENTRY_DSN=None`. Release CI injects DSNs. Runtime `SENTRY_DSN` can override. `vibe/observability/sentry.py:19-24,229-253`, `vibe/cli-rust/src/observability/sentry.rs:19-20,62-75`, `scripts/ci/inject-sentry-dsn.sh:34-55`. |
| `GET https://pypi.org/simple/mistral-vibe/` | Direct update check | Rust reqwest, `Accept: application/vnd.pypi.simple.v1+json`, five-second timeout, no redirects. Reads PyPI version/file metadata. `vibe/cli-rust/src/update_notifier/gateway.rs:13-15,108-126,147-195`. |
| Package-manager configured indexes and formula sources | Update check for uv/brew installs | Delegates to `uv tool list --outdated` or `brew outdated --json=v2 mistral-vibe`. The manager owns destinations and auth. `update_notifier/gateway.rs:199-249`, `uv_oracle.rs:195`, `brew_oracle.rs:73`. |
| Package-manager configured download URLs | User-triggered upgrade | Runs `uv tool upgrade mistral-vibe` and `brew upgrade mistral-vibe`. This is an update action, not an automatic inference side channel. `update_notifier/update.rs:18-19,263-291`. |
| WebSocket `wss://api.mistral.ai/v1/audio/transcriptions/realtime?model={model}` | Voice transcription | Default model `voxtral-mini-transcribe-realtime-2602`. Python SDK uses bearer, Vibe User-Agent, and JSON `x-metadata`. Rust uses credential headers and direct tungstenite. `vibe/core/config/vibe_schema.py:269-281`, `vibe/cli/transcribe/mistral_transcribe_client.py:79-106`, `vibe/cli-rust/src/voice/transcribe.rs:25-69,123-134`. |
| `POST API/v1/audio/speech` | Text-to-speech | JSON model, input, voice ID, response format, metadata, stream false. Response JSON has base64 `audio_data`. Python SDK and direct Rust reqwest implementations exist. `vibe/cli/tts/mistral_tts_client.py:58-73`, `vibe/cli-rust/src/tts.rs:39-69,80-110,146-154`. |
| `GET API/v2/agents/sessions/{id}/callbacks/stream` | Follow a VibeBot session | Platform credential, SSE. Handles `callbacks` and `session_updated` events. Optional bot-follow feature. `vibe/app_server/_vibe_bot.py:1097-1126,1357-1358`. |
| `GET API/v2/agents/sessions/{id}/callbacks` | Read open VibeBot callbacks | Platform credential, thirty-second timeout. `_vibe_bot.py:1146-1161`. |
| `POST API/v2/agents/sessions/{id}/callback/result` | Deliver a local VibeBot tool result | JSON `{"result":...}`, platform credential, thirty-second timeout. `_vibe_bot.py:1186-1204`. |
| User-configured MCP URL | External MCP tools and resources | HTTP(S) streamable transport, JSON-RPC, optional SSE response. GET/POST/DELETE transport operations depend on the MCP session. Static headers/API key or OAuth. `vibe/core/tools/mcp/tools.py:122-148`, `R/vibe/_mcp_transport.py:198-224,601-623`. |
| MCP-discovered authorization/resource metadata URLs | External MCP OAuth | Resource metadata and authorization-server discovery, dynamic registration where needed, authorization-code and refresh grants. Destinations come from configured MCP server metadata. `vibe/core/auth/_mcp_oauth_provider.py:55-57,143-195`, `vibe/core/auth/mcp_oauth.py:642-692,772-807`. |
| Configured generic provider `/chat/completions` | OpenAI-compatible chat backend | JSON/SSE. Backend-specific credential and extra headers. `R/vibe/adapters/generic/_openai_chat.py:120,193-235,288,347-385`. |
| Configured generic provider `/responses` | Optional OpenAI Responses backend | JSON/SSE. This is distinct from native Mistral backend chat. `R/vibe/adapters/generic/_openai_responses.py:526,665-704`. |
| Configured generic provider `/v1/messages` | Anthropic backend | Anthropic JSON/SSE, `anthropic-version`, optional `x-api-key`. `R/vibe/adapters/generic/_anthropic.py:368,476-528`. |
| `https://bedrock-runtime.{region}.amazonaws.com/anthropic/v1/messages` | Optional Bedrock Anthropic backend | Bearer/API key path or AWS SigV4. Region and custom base are configurable. `R/vibe/adapters/generic/_bedrock.py:57-84,118-193`. |
| `https://{region}-aiplatform.googleapis.com/v1/projects/{project}/locations/{region}/publishers/anthropic/models/{model}:rawPredict` | Optional Vertex Anthropic backend | Google ADC bearer. `global` uses `https://aiplatform.googleapis.com`. Streaming action is `streamRawPredict`. `R/vibe/adapters/generic/_vertex.py:37-65,151-163`. |
| Google ADC token, STS, or metadata destinations | Optional Vertex credential refresh | `google.auth.default()` and `creds.refresh(Request())` delegate to credential type. No single fixed token URL covers all ADC types. `_vertex.py:50-70`. |
| GitHub/GitLab API destinations via `gh`/`glab` | PR/MR artifact sync | GitHub GraphQL and rate-limit reads. GitLab MR, pipeline/jobs, and approval reads. External CLI owns credentials and HTTP. `vibe/core/git/forge_sync.py:1019,1042-1054,1251-1265,1307-1355`. |
| Configured Git remote over HTTPS or SSH | Refresh a remote branch before worktree creation or continuation | Git owns its wire protocol and trusted credential helpers. Vibe restricts network transports to explicit SSR/vibe/HTTPS remotes. The worktree caller also permits local files. `vibe/core/git/fetch.py:1-34,143-160,178-195`, `vibe/core/git/repo.py:730-768`, `vibe/core/git/worktree/repository.py:670-692`. |
| Arbitrary destinations from approved tools/hooks/MCP subprocesses | User/agent work | A shell, plugin, MCP server, or hook can run another network client. No finite hostname list can describe this configured behavior. These requests are not native Vibe billing attribution packets. |

There is no native Vibe call site for FIM/completions or embeddings in this source tree.
The SDK contains these APIs, but their presence does not make Vibe call them.
There is a per-model `GET /v1/models/{id}` lookup. The source does not call the SDK's full model-list endpoint.
The separate dynamic catalogue is `/v1/model-catalog?surface=vibe-code` under the default provider base.

`web_fetch.py` defines a legacy tool schema and permissions. It does not contain an HTTP fetch implementation.
The current setting migration says that `connector_web_search_open_url` performs page fetches.
Thus, the model's web search/open URL capability normally crosses the connector gateway above.
Sources: `vibe/core/tools/builtins/web_fetch.py:38-100`, `vibe/core/config/_setting_keys.py:54`, `vibe/app_server/_unified_tool_projection.py:2554`.

### Authentication packets and trust boundaries

#### Browser API-key sign-in

PKCE uses a random verifier and `BASE64URL(SHA256(verifier))` without padding.
The CLI sends the challenge when it creates a process. It sends the verifier only in the final exchange.
The server returns the API key after the browser flow completes.
Sources: `vibe/setup/auth/browser_sign_in.py:203-212`, `http_browser_sign_in_gateway.py:83-93,195-204`.

This is ordinary login proof. It is not a signature over each inference request.
Returned poll and browser URLs must remain under their configured origin and base path.
Explicit split-horizon configuration can rewrite an origin after validation.
The Rust wizard implements the same create/poll/exchange packets.
Sources: `http_browser_sign_in_gateway.py:245-299`, `vibe/cli-rust/src/setup/auth/sign_in_gateway.rs:110-118,177,218-225`.

#### OIDC

The default issuer is `https://auth.mistral.ai`.
The public CLI registration is `829da7e7-628f-4795-829a-8cca609c76d4`.
The default audience is `https://api.mistral.ai`.
The default redirect is `http://127.0.0.1:8766/callback`.
The default scope is `openid offline_access email profile`.
Environment variables can replace issuer, client ID, audience, redirect, and scope.
Source: [OIDC configuration](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/setup/auth/_oidc_config.py#L33), lines 33-46 and 80-112.

The source also registers the `auth.globalaegis.net` issuer, its API audience, and its Chat/Console web origins.
It does not hardcode a token endpoint at `chat.mistral.ai`.
It discovers token endpoints from the issuer.
The type `OidcFlow` permits `device`, but the implemented login flow in `_oidc_service.py` is the browser code flow.
There is no outgoing device-authorization request in this source.

Inference uses `Authorization: Bearer <ID token>` and `x-external-organization-id`.
It also sends `x-external-workspace-id` when a workspace exists.
OIDC permits only the audience origin and registered first-party web origins.
It does not follow redirects with user tokens.
Sources: `_cli_oidc_platform_credentials.py:176-210`, `_oidc_runtime.py:152-182`, `_oidc_tenant.py:40-50`.

OIDC refresh starts when token expiration is within thirty seconds or after a credential rejection.
The token provider serializes refresh and guards rotation across account changes.
The refresh result must preserve the authenticated subject.
Sources: `_oidc_service.py:333-405`, `_oidc_client.py:193-219`.

`MistralPlatformHTTPClient` owns authorization and TLS verification.
It rejects a request outside its configured origin/base path.
It refuses caller authorization overrides and redirects.
Sources: `vibe/core/platform_auth/_http.py:37-115`.
The more general `credential_request` sends resolved credential headers and records a 401 rejection.
It follows redirects only when the credential snapshot permits them.
Source: `vibe/core/platform_auth/_mistral.py:152-199`.

#### MCP OAuth

External MCP OAuth is separate from CLI Mistral OIDC.
The MCP client can discover protected-resource metadata and authorization-server metadata.
It can use dynamic client registration or a configured client ID/metadata URL.
Its authorization-code flow uses a local loopback callback.
It stores tokens in the OS keyring and refreshes them when needed.
Sources: `vibe/core/auth/mcp_oauth.py:254-340,642-692`, `_mcp_oauth_provider.py:143-195`.

A server-issued OAuth client secret is a supported path.
The provider selects `client_secret_basic` or `client_secret_post` from the authorization server's advertised methods.
This is an external MCP server's credential, not an embedded Vibe secret.
Source: `_mcp_oauth_provider.py:60-100`.

The login probe sends a genuine MCP `initialize` POST and, if needed, `tools/list` POST.
It uses `Accept: application/json, text/event-stream` and preserves the returned MCP session ID.
Source: `mcp_oauth.py:753-807`.
The current runtime uses `streamable_http_client` for remote MCP sessions.
No separate legacy SSE-client or WebSocket MCP transport appears in the audited runtime source.
Source: `R/vibe/_mcp_transport.py:198-224`.

### Telemetry and feedback packet format

The datalake packet is ordinary authenticated JSON:

```json
{
  "event": "vibe.request_sent",
  "properties": {
    "model": "<wire model>",
    "reasoning_effort": "<value>",
    "nb_context_chars": 0,
    "nb_context_messages": 0,
    "nb_prompt_chars": 0,
    "call_source": "vibe_code",
    "call_type": "main_call",
    "message_id": "<optional>",
    "attachment_counts": {}
  },
  "correlation_id": "<optional>"
}
```

`build_client_event_metadata()` adds the common base fields before event-specific properties.
Event-specific properties can override a common field because the code merges `base | properties`.
`correlation_id` appears only when nonempty.
The client sends no signature over this payload.
Source: [telemetry sender](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/telemetry/send.py#L441), lines 441-500.

The sender checks `enable_telemetry` and an available Mistral credential.
It uses five-second HTTP timeouts, at most ten connections, and five retained connections.
It bounds credential resolution and sending together to five seconds.
Errors are ignored after the event task starts.
It has no response challenge or telemetry-acknowledgment dependency before a chat request.
Sources: `send.py:341-381,471-504`.

#### Built-in event catalogue

The entries below give the event payload additions. Common client metadata applies to all entries.
These packets share one endpoint. They are not separate private protocols.

| Event | Payload additions or meaning | Source |
| --- | --- | --- |
| `vibe.tool_call_finished` | Ordinary calls: `tool_name,status,decision,approval_type,approval_source,agent_profile_name,approval_policy,model,nb_files_created,nb_files_modified,file_extension,message_id,error_code,error_reason`. Shell calls add quality fields. Subagent calls add operation, outcome, depth, and optional profile source. | `send.py:206-246,249-303` |
| `vibe.auto_compact_triggered` | Context tokens before compaction, threshold, status, optional session lineage | `send.py:513-530` |
| `vibe.compaction_failed` | `reason` is `tool_call` or `empty_summary`, optional lineage | `send.py:532-543` |
| `vibe.new_session` | Presence/counts for AGENTS, skills, MCP, models, hooks, mode/client/version, config snapshot, optional start link | `send.py:545-588` |
| `vibe.session_closed` | Reason | `send.py:590-592` |
| `vibe.config.updated` | Changed field names and target layers | `send.py:594-599` |
| `vibe.agent_mode.selected` | Previous/new agent, trigger | `send.py:601-606` |
| `vibe.approval_policy.selected` | Previous/new policy, trigger | `send.py:608-617` |
| `vibe.tool_approval.resolved` | Tool name, decision, path scope, agent profile, policy, wait time, subagent flag, feedback-presence flag, message ID | `send.py:619-652` |
| `vibe.turn.failed` | Error code, HTTP status, message ID | `send.py:654-662` |
| `vibe.remote_plugins.sync.done` | Status, error/skip codes, trigger, counts, elapsed time | `send.py:664-692` |
| `vibe.hook.triggered` | Hook type, plugin origin flag | `send.py:694-696` |
| `vibe.admin_config_applied` | Outcome, optional enforced-field count and error-presence flag | `send.py:698-710` |
| `vibe.onboarding_api_key_added` | Version, custom-domain flag | `send.py:712-716` |
| `vibe.request_sent` | Model, reasoning effort, character/message counts, call type/source, message ID, attachment counts | `send.py:718-745` |
| `vibe.tool_call.detected` | Response-repair reason codes, counts, model/backend/API style/call type/status/message ID | `send.py:747-778` |
| `vibe.ready` | Initialization duration and startup properties | `send.py:780-789` |
| `vibe.user_rating_feedback` | Rating, version, model, last correlation ID | `send.py:791-796` |
| `vibe.artifact_detected` | Forge provider, CLI source, command-match flag, message ID | `vibe/core/telemetry/session.py:188-205` |
| `vibe.artifact_created` | Provider, draft flag, host type, repo-ID/title-presence flags, message ID, source | `session.py:207-237` |
| `vibe.artifact_mark_viewed` | Artifact and already-viewed counts | `session.py:239-246` |
| `vibe.artifact_detection_failed` | Error type, provider, stage | `session.py:248-265` |
| `vibe.artifact_synced` | Provider, trigger, changed flag | `session.py:267-282` |
| `vibe.artifact_sync_failed` | Provider, trigger, error type | `session.py:284-295` |
| `vibe.onboarding_sign_in.started` | Attempt ID, OIDC/browser auth descriptors, start timestamp, call source, main-call false, empty metadata | `vibe/app_server/_setup_oidc.py:115-158` |
| `vibe.onboarding_sign_in.done` | Same descriptors, status, elapsed time, optional error type/reason | `_setup_oidc.py:159-199` |
| `vibe.storage_scan.done` | Status, partial reason, time-limit/full flags, size/count/duration buckets, platform | `vibe/app_server/_storage_usage/telemetry.py:24,87-106,153-166` |
| `vibe.worktree.created` | `copy_on_write,checkout_ms` | `vibe/app_server/_unified_harness_backend_adapter.py:19428-19446` |
| `vibe.session_branched` | `source_session_id,new_session_id,root_session_id` | `_unified_harness_backend_adapter.py:19448-19458` |
| `vibe.plugin_mention.resolved` | `input_kind,nb_plugins_mentioned,nb_plugins_dropped,nb_plugins_hinted,nb_builtin_plugins,nb_skills_loaded,message_id` | `_unified_harness_backend_adapter.py:20324-20337`, `vibe/app_server/_plugin_mention.py:182-191` |
| `vibe.tool_classification` | `tool_name,verdict,tier,reason,outcome,escalated,latency_ms,classifier_model,classifier_prompt_version,risk_level,user_authorization,approval_grant,error_type,turn_id,call_id`. Omits absent values. | `_unified_harness_backend_adapter.py:22720-22740` |
| `vibe.loop_session_reopen.done` | `status,is_takeover,session_count,outcome_counts,overdue_count,overdue_fired_count,is_timed_out,duration_ms` | `vibe/app_server/server.py:3756-3761`, `vibe/app_server/_left_turns.py:238-261` |
| Client/feature-supplied event names | The app-server telemetry API accepts event name/properties and uses this same sender | `_unified_harness_backend_adapter.py:2570-2579,10806-10810,11580-11591` |

A static event-name table cannot enumerate all caller-supplied names.
It can enumerate the endpoint, transport, envelope, auth, and built-in constructors, as above.
Shell quality fields are `command_environment,drive_path_forms,is_stderr_discarded,is_output_empty,is_exit_nonzero,repeat_kind`.
Subagent fields are `subagent_operation,subagent_outcome,subagent_depth`, and optional `subagent_profile_source`.
The subagent constructor includes a smaller common tool payload. It does not include ordinary-call approval-source or error fields.
Source: `send.py:226-245,278-303`.
Voice-manager events use the same telemetry plumbing.
Their names are `vibe.audio.transcription.start`, `vibe.audio.transcription.cancel_recording`, `vibe.audio.transcription.done`, and `vibe.audio.transcription.error`.
Source: `vibe/cli/voice_manager/voice_manager.py:260,270,289,304`.

GrowthBook requests are separate from datalake events.
Their attributes include user ID, entrypoint, harness, agent/client versions, OS/architecture, terminal, custom-prompt flag, organization/workspace/customer, and plan.
Source: `vibe/core/experiments/models.py:12-40`.
Experiments require telemetry, experiment opt-in, and a non-self-hosted deployment.
Crash reporting requires telemetry and a non-self-hosted deployment.
Source: `vibe/core/config/_self_hosted.py:38-51`.
There is no direct PostHog client in the audited code.

OTel is a separate optional transport. It defaults off.
The source creates agent, model, and tool spans and a batch exporter.
It can include tool arguments before the configured redaction exporter filters attributes.
Sources: `vibe/core/tracing.py:87-131,192-240`, `vibe/core/config/vibe_schema.py:1316-1336`.

Sentry DSNs are not request-authentication secrets or model-usage signatures.
The source uses SDK crash envelopes. The DSN chooses the actual ingestion host/project.
Rust permits `SENTRY_DSN` to override the compiled DSN.
Python ACP uses the compiled DSN first, then `SENTRY_DSN` as a fallback.
The Rust CLI passes its selected DSN to the Python app server through `VIBE_CRASH_REPORT_DSN`.
Python removes that environment value before tools can inherit it.
Python removes breadcrumbs, redacts secrets, and scrubs paths.
The terminal crash client assigns a random per-launch ID, not a persistent hardware ID.
Sources: `vibe/observability/sentry.py:23-27,157-214,229-253`, `vibe/cli-rust/src/observability/sentry.rs:30-31,62-75,111-118`.

### Voice packet details

The realtime WS session first sends:

```json
{"type":"session.update","session":{"audio_format":{"encoding":"pcm_s16le","sample_rate":16000},"target_streaming_delay_ms":500}}
```

It then sends `{"type":"input_audio.append","audio":"<base64 PCM>"}` per chunk.
It ends with `{"type":"input_audio.flush"}` and `{"type":"input_audio.end"}`.
The receive loop handles `session.created`, `transcription.text.delta`, `transcription.done`, and `error`.
The Rust client sends credentials in the upgrade request.
It does not add the Python client's `x-metadata` header in this implementation.
Source: [Rust realtime client](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/cli-rust/src/voice/transcribe.rs#L25), lines 25-69 and 94-116.

The Rust speech client reconstructs the SDK speech request directly:

```json
{"model":"<speech model>","input":"<text>","metadata":{},"stream":false,"voice_id":"<voice>","response_format":"wav"}
```

It uses a sixty-second timeout and reads JSON `audio_data` as base64.
Its User-Agent is `mistral-client-python/Mistral-Vibe/3.2.0`, despite a Rust HTTP implementation.
Its short audio metadata has OS, version, session ID, `secondary_call`, and `vibe_code`.
Sources: `vibe/cli-rust/src/tts.rs:10,44-69,80-110,133-154`.

### TLS, optional mTLS, signatures, binaries, and fingerprints

The Python shared TLS policy uses Certifi roots by default or the configured system trust store.
`SSL_CERT_FILE` and `SSL_CERT_DIR` add trust roots.
The default Certifi path enables strict certificate validation and partial-chain trust.
Source: `vibe/utils/http.py:206-254`.

Optional `client_cert`, `client_key`, and `client_key_passphrase` select a user-provided TLS identity.
`SSLContext.load_cert_chain()` loads it. No bundled client certificate appears in the source tree.
The server sees that certificate only when it requests one.
Sources: `vibe/core/config/vibe_schema.py:1529-1551,1710-1720`, `vibe/utils/http.py:134-137,165-176`.
The harness has the same configurable certificate support at `R/vibe/_ssl.py:38-66,94-104`.

Rust reqwest clients use Rustls and bundled/system/custom root policy.
The shared update/sign-in builder disables redirects.
The speech builder disables redirects for OIDC and otherwise retains its own client policy.
The realtime WS client calls `tokio_tungstenite::connect_async` directly.
Thus, it is incorrect to assign the Python HTTP client's TLS fingerprint to every Vibe network request.
Sources: `vibe/cli-rust/Cargo.toml:35,54,58`, `utils/tls.rs:54-99`, `update_notifier/gateway.rs:108-144`, `tts.rs:133-143`, `voice/transcribe.rs:41-43`.

The Bedrock signer implements `AWS4-HMAC-SHA256` in open Python source.
It signs canonical request headers/body and computes the signature with temporary or configured AWS credentials.
This code does not run for the native Mistral SDK adapter.
Sources: `R/vibe/adapters/_sigv4.py:20,29,36-103,158-163`, `R/vibe/adapters/generic/_bedrock.py:170-193`.

OIDC validates signed JWTs. PKCE hashes a login verifier.
MCP OAuth can carry server-issued client secrets.
Local runtime code hashes requests, skills, and credentials for cache or race checks.
These mechanisms do not constitute an undisclosed Mistral inference signature.
Sources: `_oidc_client.py:155-199`, `browser_sign_in.py:203-212`, `_mcp_oauth_provider.py:60-100`, `R/vibe/_runtime.py:7591-7596`, `R/vibe/completion_profile/catalogue.py:93-103`.

The audited native Mistral adapter has no hardware serial, machine fingerprint, HMAC, encrypted attestation blob, or signed build token.
Platform/architecture/version metadata and random session IDs are plain client data.
No standard executable/library/certificate blob extensions appear in the tracked source file list.
This source result does not certify every distributed wheel or release archive byte.

The application has native open-source dependencies, including Deno/V8, Rust/PyO3 bindings, audio libraries, Git CLIs, and ordinary TLS libraries.
The Rust harness declares `deno_core`, `deno_ast`, `pyo3`, `rmcp`, and `serde` dependencies.
Release CI downloads GitHub CLI and GitLab CLI binaries from their public projects.
These packaged binaries are separate from an unknown Vibe authorization blob.
Sources: `harness/core/Cargo.toml:28-43`, `scripts/ci/download-cli-binaries.sh:114-145`, `pyproject.toml:7`.

### Exclusions and evidence limits

ACP JSON-RPC over stdio and app-server JSON-RPC methods are local control protocols.
Their method names, such as `session/prompt` or `feedback/record`, are not upstream HTTP routes.
Target-session transport delegates to a local manager attachment.
Source: `vibe/app_server/_target_session_transport.py:89-130,190-203`.

The background-process helper also uses a local TCP control channel.
It binds `127.0.0.1` on an ephemeral port and exchanges newline-delimited JSON with a local random token.
The server compares the token with `hmac.compare_digest`. It does not compute a request HMAC.
This helper does not send a packet to the Mistral API.
Sources: `R/vibe/_sandbox_helper.py:2742,2862-2870,3219,3573-3599,3746-3765`.

The user-triggered retention page, upgrade page, release-notes link, connector management page, and browser authorization page are browser navigation targets.
They are not hidden inference handshakes.
Examples: `vibe/utils/data_retention.py:3`, `vibe/app_server/_account.py:93`, `vibe/cli-rust/src/release_notes.rs:14`, `connector_catalog.py:2012-2015`.

Install and CI scripts perform separate downloads.
For example, `scripts/install.sh:112` downloads the uv installer from `https://astral.sh/uv/{version}/install.sh`.
Package installation then delegates to uv and its configured source/index.
CI downloads `gh`, `glab`, and build tools.
None of these endpoints is a prerequisite packet sent before each inference call.

The client source establishes the requests it can send.
It cannot establish private server budget checks, anti-abuse checks, token grant rules, or current policy enforcement.
Those claims require official server documentation or controlled live measurements.
No real account key or live billable inference was used for this inventory.

## 3. Transport, exact packets, and the complete locked SDK surface

### Sources and evidence

The audit read the PyPI wheel and source distribution for `mistralai==3.5.0`.
The source distribution stores the main package under `src/mistralai/`.
The wheel stores the same package under `mistralai/`.
All `S:` references below use the wheel package root.

- [Exact source distribution](https://files.pythonhosted.org/packages/6d/37/893316c192ded60ed2190617b2be38d85b40ca6718c68646078d21c8e81d/mistralai-3.5.0.tar.gz).
- [Exact wheel](https://files.pythonhosted.org/packages/ce/99/d658c482f3054895c10969abd54fd6e42e8279615d45e29007021793ab03/mistralai-3.5.0-py3-none-any.whl).
- [Pinned Vibe source](https://github.com/mistralai/mistral-vibe/tree/4f1f29beb9586757b1015728913f842bfb1f9def).

The audit also sent four synthetic requests to a local TCP listener.
The listener used `127.0.0.1`, a synthetic API key, and synthetic responses.
It did not contact Mistral inference or use a user credential.
The test ran on CPython 3.12.15 and CPython 3.14.
Both tests pinned SDK 3.5.0, HTTPX2 2.16.0, HTTPCore2 2.16.0, and Pydantic 2.14.3.
The test also installed Brotli 1.2.1.
The capture program appears in Appendix A of this report.

### Corrections to the initial premises

1. SDK 3.5.0 imports `httpx2 as httpx`. It does not send these calls through `httpx==0.28.1`.
2. `Mistral.__init__` has no `user_agent` argument. Vibe sets its User-Agent through `http_headers`.
3. Optional user-configured mTLS exists. It is not a hidden mandatory client certificate.
4. The SDK emits a `stream` JSON field for both APIs. Its defaults are `true` and `false`.
5. HTTPX2 compression support depends on the Python version and installed decoders.

Sources: `S:client/sdk.py:80`, `S:client/basesdk.py:4`, `S:client/_hooks/custom_user_agent.py:4`.
Vibe sources: `vibe/utils/http.py:517`, `vibe/app_server/_runtime.py:2520`, and the Mistral adapter at lines 149 and 187.
The full adapter path is `harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py`.

### Locked dependencies and actual transport

| Package | Vibe lock version | Lock reference | Role |
| --- | --- | --- | --- |
| `mistralai` | `3.5.0` | `uv.lock:1279` | Main Mistral inference SDK |
| `httpx2` | `2.16.0` | `uv.lock:618` | SDK and unified runtime HTTP client |
| `httpcore2` | `2.16.0` | `uv.lock:590` | HTTPX2 transport |
| `h11` | `0.16.0` | `uv.lock:568` | HTTP/1.1 framing |
| `httpx` | `0.28.1` | `uv.lock:603` | Other dependencies. Not the audited Mistral SDK transport |
| `httpcore` | `1.0.9` | `uv.lock:577` | Other dependencies |
| `brotli` | `1.2.1` | `uv.lock:107` | CPython Brotli decoder |
| `brotlicffi` | `1.2.1.0` | `uv.lock:172` | Alternative Python Brotli decoder |
| `pydantic` | `2.14.3` | `uv.lock:1615` | SDK request models |

The SDK wheel requires `httpx2>=2.13.0`, rather than an exact HTTPX2 version.
The Vibe lock supplies the exact version.
The wheel is a pure Python wheel. It does not contain a proprietary native network component.
Source: `mistralai-3.5.0.dist-info/METADATA:10`.

The default SDK constructs `httpx2.Client(follow_redirects=True)` and `httpx2.AsyncClient(follow_redirects=True)`.
Vibe supplies its own asynchronous client, transport, TLS context, credential headers, and redirect choice.
The Mistral adapter opens this client inside each completion call.
It closes the client when that completion finishes.
Connections can persist during retries within that call. The adapter does not retain this pool across separate completions.
Sources: `S:client/sdk.py:103`, `S:client/sdk.py:112`, Mistral adapter `:130-156`.

HTTPX2 2.16.0 defaults to `http1=True` and `http2=False`.
Vibe does not override these flags in `env_proxy_transport`.
The resulting protocol is HTTP/1.1.
HTTPCore2 advertises only `http/1.1` through ALPN for this configuration.
Sources: `httpx2/_client.py:1458`, `httpx2/_transports/default.py:279`, `httpcore2/_async/connection.py:131`.
Vibe source: `harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_http_transport.py:32-49`.

The default transport limits are 100 total connections and 20 idle keepalive connections.
The idle keepalive expiry is five seconds.
`httpx2.Limits()` alone shows unlimited counts. The transport instead uses `DEFAULT_LIMITS`.
Sources: `httpx2/_config.py:151-168`, `httpx2/_config.py:212-214`.

The bare HTTPX2 default timeout is five seconds.
The generated SDK chat APIs override this with 300,000 milliseconds when no SDK timeout exists.
Vibe overrides the SDK timeout again.
Its stream guard defaults are 720 seconds before first output and 300 seconds between output events.
Its HTTP read timeout is `max(720, 300) + 60 = 780` seconds.
The adapter supplies 780,000 milliseconds to the SDK.
The SDK applies that value to connect, read, write, and pool phases.
This overrides the adapter client's initial mixed timeout values for the built request.
Sources: `S:client/chat.py:890-894`, `S:client/basesdk.py:226-236`, Mistral adapter `:130-155`.
Guard source: `harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/completion_profile/stream_guard.py:18-23,67-77`.
Vibe defaults: `vibe/core/config/_defaults.py:20-25`.

Vibe disables SDK retries with `strategy="none"` and `retry_connection_errors=False`.
Its own `call_with_retries` covers opening and reading the response.
The default retry elapsed-time budget is 300 seconds.
The stream guard separately permits one stall retry when retries remain enabled.
SDK-generated retry status codes are `429`, `500`, `502`, `503`, and `504`, when a retry configuration enables them.
Sources: Mistral adapter `:103-107,239-245`, `S:client/chat.py:968-991`, guard `:23`.

Vibe applies environment and operating-system proxy settings through its own transport.
It supports CIDR and port forms in `NO_PROXY`.
It caches operating-system proxy settings for 60 seconds when the environment has no proxy variables.
TCP keepalive starts after 30 seconds. It uses three probes at ten-second intervals where the platform supports them.
Source: `_http_transport.py:32-67,98-128,139-157`.

### TLS, certificates, and byte variability

Vibe uses a normal `ssl.SSLContext` with server certificate verification.
The unified runtime combines platform roots, Certifi roots, and optional configured roots.
It can use the operating-system trust store through `truststore`.
`SSL_CERT_FILE` and `SSL_CERT_DIR` add user trust roots.
Sources: `harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_ssl.py:131-165`.

The runtime accepts a PEM client certificate, private key, and optional key password.
It loads that certificate with `SSLContext.load_cert_chain`.
This supports enterprise mTLS when a server requests it.
Default configuration supplies no client certificate.
Sources: `_ssl.py:22-39,94-106`, `vibe/app_server/_runtime.py:2531-2534`.

The audited inference path contains no request HMAC, request signing secret, hardware fingerprint, or proprietary attestation packet.
The SDK can carry server-returned thinking signatures. Those are response continuation data.
The SDK also has optional workflow payload encryption. Chat completion calls do not use that hook's operation IDs.
Sources: Mistral adapter `:552-558`, `S:client/models/thinkchunk.py:36-61`.
Workflow exclusions: `S:client/_hooks/workflow_encoding_hook.py:84-120`.

Source code does not fix one TLS ClientHello byte sequence across systems.
Python, OpenSSL, truststore, proxy settings, and certificate configuration can change the handshake.
TLS random values, key shares, TCP segmentation, and record boundaries also change between calls.
The client uses normal TLS. The audited client path provides no evidence that the server ignores TLS fingerprints.

### Exact inference headers

Default Vibe calls use the following final User-Agent, character for character:

```text
mistral-client-python/Mistral-Vibe/3.2.0
```

`with_user_agent` adds this value for backend `mistral` when provider headers have no User-Agent.
The adapter passes those headers through the SDK's `http_headers` parameter.
The SDK applies per-request headers after generated headers.
The custom User-Agent hook preserves values that start with `mistral-client-python/`.
Sources: `vibe/utils/http.py:517-537`, `vibe/app_server/_runtime.py:2520-2522`, Mistral adapter `:187-188`.
SDK sources: `client/basesdk.py:188-224`, `client/_hooks/custom_user_agent.py:8-22`.

Without Vibe's override, SDK 3.5.0 starts with this generated configuration value:

```text
speakeasy-sdk/python 3.5.0 2.935.1 1.0.0 mistralai
```

The custom hook replaces that value with `mistral-client-python/3.5.0`.
It takes the second space-separated field from the generated value.
Neither packet capture contained `x-speakeasy-user-agent` or another Speakeasy header.
The audited main SDK source declares no `x-speakeasy` header.
Sources: `S:client/_version.py:6-9`, `S:client/_hooks/custom_user_agent.py:14-20`.

| Header | Default Mistral inference value | Condition or source |
| --- | --- | --- |
| `Host` | `api.mistral.ai` | HTTPX2 derives the authority from the configured server URL |
| `Accept-Encoding` | `gzip, deflate, br` on the tested Python 3.12 environment | Brotli installed, no backports.zstd |
| `Accept-Encoding` | `gzip, deflate, br, zstd` on the tested Python 3.14 environment | Standard-library `compression.zstd` exists |
| `Connection` | `keep-alive` | HTTPX2 default |
| `Accept` | `text/event-stream` | `chat.stream_async` |
| `Accept` | `application/json` | `chat.complete_async` |
| `user-agent` | `mistral-client-python/Mistral-Vibe/3.2.0` | Default Vibe provider header |
| `Authorization` | `Bearer <credential>` | SDK bearer security or credential override |
| `content-type` | `application/json` | SDK JSON serializer |
| `x-affinity` | Current affinity callback value | Present when the runtime callback returns a value |
| `Content-Length` | Encoded JSON body byte count | HTTPX2 body framing |

Header sources: `httpx2/_client.py:113,289-300`, `S:client/basesdk.py:188-236`.
Compression sources: `httpx2/_decoders.py:18-49,446-458`.
Affinity source: `harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_runtime_config.py:614-624`.

Forked sessions retain their own telemetry identity but use their root session for cache affinity.
Thus, `x-affinity` and `metadata.session_id` need not match.
Source: V:vibe/app_server/_completion_attribution.py:3-8.

There is no universal header set across all user configurations.
Provider `extra_headers`, credential headers, OIDC, custom transports, and telemetry can add or replace headers.
The SDK adds no tenant header merely because a credential is OIDC.
The Vibe credential layer supplies those headers. Section 2 describes that layer.

The SDK supports service-account credentials separately from Vibe OIDC.
Its precedence is per-request Authorization, explicit API key, service-account token file, then `MISTRAL_API_KEY`.
The service-account hook reads the configured token file on each request.
Sources: `S:client/_hooks/service_account_auth.py:18-35,47-68`.

The SDK's explicit traceparent hook targets only workflow execute operation IDs.
It does not add that traceparent to an ordinary chat request.
The optional OpenTelemetry tracing hook can add spans when the application enables telemetry.
Sources: `S:client/_hooks/traceparent.py:11-14,56-68`, `S:client/_hooks/tracing.py:50-88`.

### Captured packet

This is the Python 3.12 synthetic stream request.
The listener address is local. Replace only its authority to compare with the official API authority.
The body contains 405 bytes. All HTTP header lines end with CRLF.
The empty line also uses CRLF. The JSON body has no trailing newline.

```http
POST /v1/chat/completions HTTP/1.1
Host: 127.0.0.1:65359
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Accept: text/event-stream
user-agent: mistral-client-python/Mistral-Vibe/3.2.0
Authorization: Bearer SYNTHETIC_KEY
content-type: application/json
x-affinity: SYNTHETIC_SESSION
Content-Length: 405

{"model":"mistral-vibe-cli-latest","messages":[{"content":"SYNTHETIC SYSTEM","role":"system"},{"content":"\u4f60\u597d","role":"user"}],"temperature":0.2,"stream":true,"metadata":{"call_source":"vibe_code","host_kind":"local"},"tools":[{"function":{"name":"arbitrary_test_tool","parameters":{"type":"object","properties":{}},"description":"Synthetic tool."},"type":"function"}],"parallel_tool_calls":true}
```

The SDK source uses `/v1/chat/completions#stream` for its streaming operation.
The HTTP request target excludes the fragment. The captured target was `/v1/chat/completions`.
`#stream` is a generated SDK operation discriminator, not a server route or query parameter.
Source: `S:client/chat.py:948-965`.

The same messages without tools or metadata produced this 169-byte nonstream body:

```json
{"model":"mistral-vibe-cli-latest","messages":[{"content":"SYNTHETIC SYSTEM","role":"system"},{"content":"\u4f60\u597d","role":"user"}],"temperature":0.2,"stream":false}
```

A bare SDK call with only the model and one user message produced this 93-byte body:

```json
{"model":"mistral-vibe-cli-latest","messages":[{"content":"x","role":"user"}],"stream":false}
```

Explicit nullable arguments remain JSON null:

```json
{"model":"mistral-vibe-cli-latest","messages":[{"content":"x","role":"user"}],"temperature":null,"stream":false,"metadata":null,"tools":null}
```

These captures prove local serialization and HTTP framing.
They do not establish server acceptance or quota attribution for the synthetic tool or prompt.

### Complete Chat request schema and omission rules

The SDK requires `model: string` and `messages: array`.
The model declaration order sets the JSON field order.
The serializer uses compact separators and Python's default ASCII escaping.
It does not compress the request body.
Sources: `S:client/models/chatcompletionrequest.py:148-307`, `S:client/models/chatcompletionstreamrequest.py:147-305`.
Serializer: `S:client/utils/serializers.py:134-151`.

| Field | SDK type | SDK default and omission | Vibe unified Mistral adapter |
| --- | --- | --- | --- |
| `model` | string | Required | Always `route.model` |
| `messages` | message array | Required | Always converted harness messages |
| `temperature` | number or null | UNSET omits. Explicit null remains | Always `route.temperature` |
| `top_p` | number or null | UNSET omits. Explicit null remains | Only when route value is not None |
| `max_tokens` | integer or null | UNSET omits. Explicit null remains | Only when `output_token_cap` returns a value |
| `stream` | boolean | `false` for complete, `true` for stream. None omits | SDK chooses by method |
| `stop` | string, string array, or null | UNSET omits. Explicit null remains | Not set by this adapter |
| `random_seed` | integer or null | UNSET omits. Explicit null remains | Not set |
| `metadata` | object or null | UNSET omits. Explicit null remains | Only when metadata mapping is nonempty |
| `response_format` | response format object | None omits | Not set |
| `tools` | tool array or null | UNSET omits. Explicit null remains | Only when converted tools are nonempty |
| `tool_choice` | string or tool choice object | None omits | Not set |
| `presence_penalty` | number or null | UNSET omits. Explicit null remains | Not set |
| `frequency_penalty` | number or null | UNSET omits. Explicit null remains | Not set |
| `min_tokens` | integer or null | UNSET omits. Explicit null remains | Not set |
| `repetition_penalty` | number or null | UNSET omits. Explicit null remains | Not set |
| `top_k` | integer or null | UNSET omits. Explicit null remains | Not set |
| `logprobs` | boolean or null | UNSET omits. Explicit null remains | Not set |
| `top_logprobs` | integer or null | UNSET omits. Explicit null remains | Not set |
| `prompt_logprobs` | boolean or null | UNSET omits. Explicit null remains | Not set |
| `top_prompt_logprobs` | integer or null | UNSET omits. Explicit null remains | Not set |
| `n` | integer or null | UNSET omits. Explicit null remains | Not set |
| `prediction` | prediction object | None omits | Not set |
| `parallel_tool_calls` | boolean | None omits | `true` when tools exist. Otherwise absent |
| `reasoning_effort` | open string enum or null | UNSET omits. Explicit null remains | Only when route produces a setting |
| `prompt_mode` | open string enum or null | UNSET omits. Explicit null remains | Not set |
| `guardrails` | guardrail object array or null | UNSET omits. Explicit null remains | Not set |
| `prompt_cache_key` | string or null | UNSET omits. Explicit null remains | Not set |
| `service_tier` | `auto`, `standard_only`, or null | UNSET omits. Explicit null remains | Not set |
| `safe_prompt` | boolean | None omits | Not set |

The SDK also accepts call options `retries`, `server_url`, `timeout_ms`, and `http_headers`.
These call options do not become JSON body fields.
Known reasoning values are `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`.
The SDK also accepts unrecognized strings through its open enum.
The server can restrict values for each model.
Sources: `S:client/chat.py:784-847`, `S:client/models/reasoningeffort.py:8-19`.

The SDK accepts system, user, assistant, and tool messages.
Message content can be text or typed content chunks, subject to the message schema.
Assistant messages can contain `tool_calls`. Their SDK default also includes `prefix:false` when serialized.
Tool calls contain a function name and arguments. Arguments can be a JSON object or a string in the SDK model.
The Vibe adapter emits tool argument JSON strings.
Sources: `S:client/models/chatcompletionrequest.py:45-64`, `S:client/models/assistantmessage.py:31-77`.
Tool sources: `S:client/models/toolcall.py:11-25`, `S:client/models/functioncall.py:9-23`.

The adapter converts every exposed tool to the native function wrapper:

```json
{"type":"function","function":{"name":"<tool.name>","description":"<tool.description>","parameters":{}}}
```

The SDK supports optional function `strict` too. This adapter does not set it.
The wrapper applies to `run_typescript` and classic function tools alike.
Source: Mistral adapter `:723-749`, `S:client/models/function.py:10-24`.
Section 5 identifies the tools that reach this adapter in each host mode.

Vibe sends at most eight images per request and replaces older images with a text marker.
It replays supported reasoning as structured `thinking` chunks, including continuation metadata.
Sources: Mistral adapter `:93-99,568-609,723-737`.

### Response schemas and streaming behavior

| Response object | Fields | Exact source |
| --- | --- | --- |
| Nonstream completion | Required `id`, `object`, `model`, `usage`, `created`, `choices` | `S:client/models/chatcompletionresponse.py:11-31` |
| Nonstream choice | Required `index`, `finish_reason`. Optional `message`, `messages`, `logprobs`, `prompt_logprobs` | `S:client/models/chatcompletionchoice.py:23-57` |
| Stream chunk | Required `id`, `model`, `choices`. Optional `object`, `created`, `usage` | `S:client/models/completionchunk.py:15-35` |
| Stream choice | Required `index`, `delta`, nullable `finish_reason`. Optional logprob fields | `S:client/models/completionresponsestreamchoice.py:22-52` |
| Delta | Optional nullable `role`, `content`, `tool_calls`, `tool_call_id`, `index`, `metadata` | `S:client/models/deltamessage.py:28-50` |
| Usage | `prompt_tokens`, `completion_tokens`, `total_tokens`. Optional `prompt_audio_seconds`, `service_tier`. Allows extra properties | `S:client/models/usageinfo.py:17-40` |
| Tool call | Required `function`. Defaults `id:"null"`, `type:"function"`, `index:0` | `S:client/models/toolcall.py:11-25` |
| Function call | Required `name` and `arguments`. Arguments can be an object or string | `S:client/models/functioncall.py:9-23` |

Nonstream finish reasons include `stop`, `length`, `model_length`, `error`, and `tool_calls`.
Stream known finish reasons include `stop`, `length`, `error`, and `tool_calls`.
Both SDK enums preserve unrecognized strings.

Content supports text, image URL, reference, file, input audio, document URL, resource, resource link, and thinking chunks.
The open content union preserves unknown variants in an `UnknownContentChunk` wrapper.
Source: `S:client/models/contentchunk.py:22-83`.

SSE arrives as `data: <JSON>` events with a `[DONE]` sentinel.
The parser handles partial byte chunks, CR/LF boundary forms, multiline events, and a UTF-8 BOM.
It closes the response when iteration ends.
Sources: `S:client/chat.py:994-1003`, `S:client/utils/eventstreaming.py:114-184`.

Vibe collects text, reasoning, tool argument fragments, finish reason, and usage from these chunks.
It accepts content as either a string or a chunk list.
It keeps the latest reported usage and uses tool indices to merge fragments.
It adjusts an inconsistent stop reason when usable tool calls exist.
It treats `finish_reason:"error"` as an incomplete provider stream.
Sources: Mistral adapter `:270-312,332-385,752-793`.

The SDK maps HTTP 422 JSON errors to `HTTPValidationError`.
Other 4xx and 5xx responses become `SDKError` with the response body.
The client source does not define private quota or prompt validation rules.
Source: `S:client/chat.py:1004-1017`.

### SDK telemetry and other dynamic endpoints

SDK telemetry is opt-in through `MISTRAL_SDK_TELEMETRY` or explicit configuration.
The default exporter target is `https://api.mistral.ai/telemetry/v1/traces`.
`MISTRAL_OTLP_TRACES_ENDPOINT` can replace it.
The exporter uses OTLP over HTTP and bearer authorization.
The SDK applies redaction in its dedicated exporter mode.
Sources: `S:extra/observability/telemetry.py:29-39,79-91,205-240,313-366`.

| Dynamic or extra endpoint | Client and trigger | Source |
| --- | --- | --- |
| `WS(S) {server}/v1/audio/transcriptions/realtime?model=...` | Optional realtime transcription client | `S:extra/realtime/transcription.py:49-68,111-129` |
| `POST {server}/v1/audio/workers/registration-token` | Optional voice-agent worker registration | `S:extra/voice_agents/worker.py:25,101` |
| LiveKit URL from audio session data | Optional voice-agent session. LiveKit opens signaling and media transport | `S:extra/voice_agents/transport.py:179` |
| `{server}/v1/connectors-gateway/{quoted_connector}/mcp` | MCP Streamable HTTP through connectors gateway | `S:extra/connectors_gateway.py:23,52-61,137-148` |
| `{server}/v1/connectors-gateway/{quoted_connector}/http/{relative_path}` | HTTP connector gateway wrapper. It confines requests to that connector path | `S:extra/connectors_gateway.py:167-198` |
| `GET {mcp_server}/.well-known/oauth-authorization-server` | Optional MCP OAuth discovery | `S:extra/mcp/auth.py:42-51` |
| `{mcp_server}/authorize`, `/token`, `/register` | OAuth fallback endpoints. Discovery can supply different URLs | `S:extra/mcp/auth.py:65-87` |
| `POST {registration_endpoint}` | Dynamic MCP OAuth client registration | `S:extra/mcp/auth.py:90-109` |
| Configured MCP SSE or Streamable HTTP URL | Optional SDK MCP clients. SSE also supports token and refresh requests | `S:extra/mcp/sse.py:79-114,130-145`, `S:extra/mcp/streamable_http.py:61-84` |
| Configured AWS S3, Azure Blob, or GCS object endpoint | Optional workflow payload offloading | `S:extra/workflows/encoding/storage/_s3.py:67`, `_azure.py:42-55`, `_gcs.py:25-35,44-54` |
| GCP metadata or token service selected by Google auth | Optional GCP credential provider | `S:gcp/client/sdk.py:66-75,89-105`. Vibe uses its own GCP credential adapter |

These SDK capabilities do not imply that Vibe calls every endpoint.
Section 2 maps reachable Vibe callers separately.
No finite host list can cover user-configured MCP servers, connectors, cloud storage, or custom base URLs.
The complete generated static operation inventory follows.

### Complete generated SDK method and path inventory

The appendix lists each unique file, method, and literal path from SDK request builders.
It includes 298 entries across 53 source files, including optional Azure and GCP packages.
It removes duplicate synchronous and asynchronous declarations of the same operation within one file.
Generated `#stream`, `#fim`, `#id`, and `#idOrName` fragments do not appear in HTTP request targets.
The inventory records declarations. It does not claim runtime use by Vibe.
Dynamic endpoints in the preceding table supplement this static list.

The GCP path hook replaces generated `/rawPredict` and `/streamRawPredict` paths with:
`/v1/projects/{project}/locations/{region}/publishers/mistralai/models/{model}:{rawPredict|streamRawPredict}`.
Source: `S:gcp/client/_hooks/registration.py:46-58`.

The main SDK defaults to `https://api.mistral.ai`.
Its named regional servers are `https://api.eu.mistral.ai` and `https://api.us.mistral.ai`.
Source: `S:client/sdkconfiguration.py:18-28`.

| Source | Method | Declared path |
| --- | --- | --- |
| `S:azure/client/chat.py:152` | `POST` | `/models/chat/completions#stream` |
| `S:azure/client/chat.py:564` | `POST` | `/models/chat/completions` |
| `S:azure/client/ocr.py:92` | `POST` | `/providers/mistral/azure/ocr` |
| `S:client/accesses.py:51` | `GET` | `/v1/libraries/{library_id}/share` |
| `S:client/accesses.py:255` | `PUT` | `/v1/libraries/{library_id}/share` |
| `S:client/accesses.py:476` | `DELETE` | `/v1/libraries/{library_id}/share` |
| `S:client/agents.py:168` | `POST` | `/v1/agents/completions` |
| `S:client/agents.py:600` | `POST` | `/v1/agents/completions#stream` |
| `S:client/audio_agents.py:54` | `GET` | `/v1/audio/agents` |
| `S:client/audio_agents.py:324` | `POST` | `/v1/audio/agents` |
| `S:client/audio_agents.py:530` | `GET` | `/v1/audio/agents/{agent_id}` |
| `S:client/audio_agents.py:735` | `PUT` | `/v1/audio/agents/{agent_id}` |
| `S:client/audio_agents.py:951` | `DELETE` | `/v1/audio/agents/{agent_id}` |
| `S:client/audio_agents.py:1143` | `GET` | `/v1/audio/agents/{agent_id}/versions` |
| `S:client/audio_agents.py:1414` | `GET` | `/v1/audio/agents/{agent_id}/sessions` |
| `S:client/audio_sessions.py:97` | `POST` | `/v1/audio/sessions` |
| `S:client/audio_sessions.py:342` | `GET` | `/v1/audio/sessions/{session_id}` |
| `S:client/audio_sessions.py:532` | `DELETE` | `/v1/audio/sessions/{session_id}` |
| `S:client/beta_agents.py:98` | `POST` | `/v1/agents` |
| `S:client/beta_agents.py:365` | `GET` | `/v1/agents` |
| `S:client/beta_agents.py:604` | `GET` | `/v1/agents/pages` |
| `S:client/beta_agents.py:902` | `GET` | `/v1/agents/{agent_id}` |
| `S:client/beta_agents.py:1153` | `PATCH` | `/v1/agents/{agent_id}` |
| `S:client/beta_agents.py:1408` | `DELETE` | `/v1/agents/{agent_id}` |
| `S:client/beta_agents.py:1599` | `PATCH` | `/v1/agents/{agent_id}/version` |
| `S:client/beta_agents.py:1798` | `GET` | `/v1/agents/{agent_id}/versions` |
| `S:client/beta_agents.py:1997` | `GET` | `/v1/agents/{agent_id}/versions/{version}` |
| `S:client/beta_agents.py:2196` | `PUT` | `/v1/agents/{agent_id}/aliases` |
| `S:client/beta_agents.py:2392` | `GET` | `/v1/agents/{agent_id}/aliases` |
| `S:client/beta_agents.py:2585` | `DELETE` | `/v1/agents/{agent_id}/aliases` |
| `S:client/beta_prompts.py:69` | `GET` | `/v2/prompts` |
| `S:client/beta_prompts.py:360` | `POST` | `/v2/prompts` |
| `S:client/beta_prompts.py:570` | `GET` | `/v2/prompts/{prompt_id}` |
| `S:client/beta_prompts.py:753` | `DELETE` | `/v2/prompts/{prompt_id}` |
| `S:client/beta_prompts.py:941` | `PATCH` | `/v2/prompts/{prompt_id}` |
| `S:client/beta_prompts.py:1135` | `GET` | `/v2/prompts/{prompt_id}/versions` |
| `S:client/beta_prompts.py:1322` | `POST` | `/v2/prompts/{prompt_id}/versions` |
| `S:client/beta_prompts.py:1529` | `GET` | `/v2/prompts/{prompt_id}/versions/{version}` |
| `S:client/beta_prompts.py:1720` | `PATCH` | `/v2/prompts/{prompt_id}/versions/{version}` |
| `S:client/chat.py:262` | `POST` | `/v1/chat/completions` |
| `S:client/chat.py:712` | `POST` | `/v1/chat/completions#stream` |
| `S:client/classifiers.py:58` | `POST` | `/v1/moderations` |
| `S:client/classifiers.py:267` | `POST` | `/v1/chat/moderations` |
| `S:client/classifiers.py:476` | `POST` | `/v1/classifications` |
| `S:client/classifiers.py:680` | `POST` | `/v1/chat/classifications` |
| `S:client/connectors.py:123` | `POST` | `/v1/connectors` |
| `S:client/connectors.py:331` | `GET` | `/v1/connectors` |
| `S:client/connectors.py:546` | `GET` | `/v1/connectors/{connector_id_or_name}/auth_url` |
| `S:client/connectors.py:751` | `PUT` | `/v1/connectors/{connector_id}/share` |
| `S:client/connectors.py:941` | `DELETE` | `/v1/connectors/{connector_id}/share` |
| `S:client/connectors.py:1131` | `PUT` | `/v1/connectors/{connector_id}/organization/share` |
| `S:client/connectors.py:1321` | `DELETE` | `/v1/connectors/{connector_id}/organization/share` |
| `S:client/connectors.py:1514` | `POST` | `/v1/connectors/{connector_id}/{consumer_scope}/activate` |
| `S:client/connectors.py:1710` | `POST` | `/v1/connectors/{connector_id}/{consumer_scope}/deactivate` |
| `S:client/connectors.py:1917` | `POST` | `/v1/connectors/{connector_id_or_name}/tools/{tool_name}/call` |
| `S:client/connectors.py:2147` | `GET` | `/v1/connectors/{connector_id_or_name}/tools` |
| `S:client/connectors.py:2353` | `GET` | `/v1/connectors/{connector_id_or_name}/authentication_methods` |
| `S:client/connectors.py:2553` | `GET` | `/v1/connectors/{connector_id_or_name}/organization/credentials` |
| `S:client/connectors.py:2755` | `GET` | `/v1/connectors/{connector_id_or_name}/workspace/credentials` |
| `S:client/connectors.py:2957` | `GET` | `/v1/connectors/{connector_id_or_name}/user/credentials` |
| `S:client/connectors.py:3153` | `DELETE` | `/v1/connectors/{connector_id_or_name}/user/credentials` |
| `S:client/connectors.py:3367` | `POST` | `/v1/connectors/{connector_id_or_name}/{consumer_scope}/credentials` |
| `S:client/connectors.py:3619` | `PATCH` | `/v1/connectors/{connector_id_or_name}/{consumer_scope}/credentials` |
| `S:client/connectors.py:3853` | `DELETE` | `/v1/connectors/{connector_id_or_name}/{consumer_scope}/credentials/{credentials_name}` |
| `S:client/connectors.py:4052` | `GET` | `/v1/connectors/{connector_id_or_name}#idOrName` |
| `S:client/connectors.py:4252` | `PATCH` | `/v1/connectors/{connector_id}#id` |
| `S:client/connectors.py:4463` | `DELETE` | `/v1/connectors/{connector_id}#id` |
| `S:client/conversations.py:471` | `POST` | `/v1/conversations` |
| `S:client/conversations.py:734` | `GET` | `/v1/conversations` |
| `S:client/conversations.py:934` | `GET` | `/v1/conversations/{conversation_id}` |
| `S:client/conversations.py:1124` | `DELETE` | `/v1/conversations/{conversation_id}` |
| `S:client/conversations.py:1349` | `POST` | `/v1/conversations/{conversation_id}` |
| `S:client/conversations.py:1588` | `GET` | `/v1/conversations/{conversation_id}/history` |
| `S:client/conversations.py:1778` | `GET` | `/v1/conversations/{conversation_id}/messages` |
| `S:client/conversations.py:2016` | `POST` | `/v1/conversations/{conversation_id}/restart` |
| `S:client/conversations.py:2329` | `POST` | `/v1/conversations#stream` |
| `S:client/conversations.py:2639` | `POST` | `/v1/conversations/{conversation_id}#stream` |
| `S:client/conversations.py:2944` | `POST` | `/v1/conversations/{conversation_id}/restart#stream` |
| `S:client/datasets.py:66` | `POST` | `/v1/observability/datasets` |
| `S:client/datasets.py:271` | `GET` | `/v1/observability/datasets` |
| `S:client/datasets.py:467` | `GET` | `/v1/observability/datasets/{dataset_id}` |
| `S:client/datasets.py:657` | `DELETE` | `/v1/observability/datasets/{dataset_id}` |
| `S:client/datasets.py:855` | `PATCH` | `/v1/observability/datasets/{dataset_id}` |
| `S:client/datasets.py:1075` | `GET` | `/v1/observability/datasets/{dataset_id}/records` |
| `S:client/datasets.py:1284` | `POST` | `/v1/observability/datasets/{dataset_id}/records` |
| `S:client/datasets.py:1504` | `POST` | `/v1/observability/datasets/{dataset_id}/imports/from-file` |
| `S:client/datasets.py:1718` | `POST` | `/v1/observability/datasets/{dataset_id}/imports/from-playground` |
| `S:client/datasets.py:1951` | `POST` | `/v1/observability/datasets/{dataset_id}/imports/from-spans` |
| `S:client/datasets.py:2184` | `POST` | `/v1/observability/datasets/{dataset_id}/imports/from-dataset` |
| `S:client/datasets.py:2393` | `GET` | `/v1/observability/datasets/{dataset_id}/exports/to-jsonl` |
| `S:client/datasets.py:2586` | `GET` | `/v1/observability/datasets/{dataset_id}/tasks/{task_id}` |
| `S:client/datasets.py:2787` | `GET` | `/v1/observability/datasets/{dataset_id}/tasks` |
| `S:client/datasets_records.py:47` | `GET` | `/v1/observability/dataset-records/{dataset_record_id}` |
| `S:client/datasets_records.py:237` | `DELETE` | `/v1/observability/dataset-records/{dataset_record_id}` |
| `S:client/datasets_records.py:427` | `POST` | `/v1/observability/dataset-records/bulk-delete` |
| `S:client/datasets_records.py:632` | `POST` | `/v1/observability/dataset-records/{dataset_record_id}/live-judging` |
| `S:client/datasets_records.py:850` | `PUT` | `/v1/observability/dataset-records/{dataset_record_id}/payload` |
| `S:client/datasets_records.py:1064` | `PUT` | `/v1/observability/dataset-records/{dataset_record_id}/properties` |
| `S:client/deployments.py:51` | `POST` | `/v1/workflows/deployments/{deployment_id}/unharden` |
| `S:client/deployments.py:271` | `GET` | `/v1/workflows/deployments` |
| `S:client/deployments.py:518` | `POST` | `/v1/workflows/deployments` |
| `S:client/deployments.py:750` | `PATCH` | `/v1/workflows/deployments/{name}` |
| `S:client/deployments.py:972` | `DELETE` | `/v1/workflows/deployments/{name}` |
| `S:client/deployments.py:1161` | `GET` | `/v1/workflows/deployments/{name}` |
| `S:client/deployments.py:1350` | `POST` | `/v1/workflows/deployments/{name}/stop` |
| `S:client/deployments.py:1536` | `POST` | `/v1/workflows/deployments/{name}/start` |
| `S:client/deployments.py:1722` | `POST` | `/v1/workflows/deployments/{name}/restart` |
| `S:client/deployments.py:1919` | `GET` | `/v1/workflows/deployments/{name}/workers` |
| `S:client/deployments.py:2152` | `GET` | `/v1/workflows/deployments/{name}/logs` |
| `S:client/deployments.py:2387` | `GET` | `/v1/workflows/deployments/{name}/logs/stream` |
| `S:client/documents.py:71` | `GET` | `/v1/libraries/{library_id}/documents` |
| `S:client/documents.py:292` | `POST` | `/v1/libraries/{library_id}/documents` |
| `S:client/documents.py:504` | `GET` | `/v1/libraries/{library_id}/documents/{document_id}` |
| `S:client/documents.py:718` | `PATCH` | `/v1/libraries/{library_id}/documents/{document_id}` |
| `S:client/documents.py:967` | `PUT` | `/v1/libraries/{library_id}/documents/{document_id}` |
| `S:client/documents.py:1198` | `DELETE` | `/v1/libraries/{library_id}/documents/{document_id}` |
| `S:client/documents.py:1400` | `GET` | `/v1/libraries/{library_id}/documents/{document_id}/text_content` |
| `S:client/documents.py:1602` | `GET` | `/v1/libraries/{library_id}/documents/{document_id}/status` |
| `S:client/documents.py:1798` | `GET` | `/v1/libraries/{library_id}/documents/{document_id}/signed-url` |
| `S:client/documents.py:1994` | `GET` | `/v1/libraries/{library_id}/documents/{document_id}/extracted-text-signed-url` |
| `S:client/documents.py:2190` | `POST` | `/v1/libraries/{library_id}/documents/{document_id}/reprocess` |
| `S:client/embeddings.py:68` | `POST` | `/v1/embeddings` |
| `S:client/evaluations.py:98` | `POST` | `/v1/observability/pipelines` |
| `S:client/evaluations.py:325` | `GET` | `/v1/observability/pipelines` |
| `S:client/evaluations.py:524` | `GET` | `/v1/observability/pipelines/{pipeline_id}` |
| `S:client/evaluations.py:745` | `PUT` | `/v1/observability/pipelines/{pipeline_id}` |
| `S:client/evaluations.py:980` | `DELETE` | `/v1/observability/pipelines/{pipeline_id}` |
| `S:client/evaluations.py:1176` | `GET` | `/v1/observability/projects/{project_slug}/evaluations_v2` |
| `S:client/evaluations.py:1374` | `GET` | `/v1/observability/evaluations_v2/{evaluation_slug}` |
| `S:client/evaluations_projects.py:53` | `GET` | `/v1/observability/projects` |
| `S:client/evaluations_projects.py:249` | `GET` | `/v1/observability/projects/{project_slug}` |
| `S:client/evaluations_records.py:50` | `GET` | `/v1/observability/evaluation-runs_v2/{run_id}/records/{record_id}` |
| `S:client/evaluations_records.py:292` | `POST` | `/v1/observability/evaluation-runs_v2/{run_id}/records/search` |
| `S:client/evaluations_runs.py:109` | `POST` | `/v1/observability/evaluations_v2/{evaluation_slug}/runs/search` |
| `S:client/evaluations_runs.py:389` | `POST` | `/v1/observability/evaluation-runs_v2/search` |
| `S:client/evaluations_runs.py:613` | `GET` | `/v1/observability/evaluation-runs_v2/{run_id}` |
| `S:client/evaluations_runs.py:805` | `GET` | `/v1/observability/evaluation-runs_v2/{run_id}/statistics` |
| `S:client/evaluations_runs.py:1034` | `POST` | `/v1/observability/evaluation-runs_v2/{run_id}/statistics/compute` |
| `S:client/events.py:92` | `GET` | `/v1/workflows/events/stream` |
| `S:client/events.py:359` | `GET` | `/v1/workflows/events/list` |
| `S:client/executions.py:51` | `GET` | `/v1/workflows/executions/{execution_id}` |
| `S:client/executions.py:243` | `GET` | `/v1/workflows/executions/{execution_id}/history` |
| `S:client/executions.py:447` | `POST` | `/v1/workflows/executions/{execution_id}/signals` |
| `S:client/executions.py:677` | `POST` | `/v1/workflows/executions/{execution_id}/queries` |
| `S:client/executions.py:892` | `POST` | `/v1/workflows/executions/{execution_id}/terminate` |
| `S:client/executions.py:1078` | `POST` | `/v1/workflows/executions/terminate` |
| `S:client/executions.py:1270` | `POST` | `/v1/workflows/executions/{execution_id}/cancel` |
| `S:client/executions.py:1456` | `POST` | `/v1/workflows/executions/cancel` |
| `S:client/executions.py:1662` | `POST` | `/v1/workflows/executions/{execution_id}/reset` |
| `S:client/executions.py:1891` | `POST` | `/v1/workflows/executions/{execution_id}/updates` |
| `S:client/executions.py:2106` | `GET` | `/v1/workflows/executions/{execution_id}/trace/info` |
| `S:client/executions.py:2292` | `GET` | `/v1/workflows/executions/{execution_id}/trace/otel` |
| `S:client/executions.py:2482` | `GET` | `/v1/workflows/executions/{execution_id}/trace/summary` |
| `S:client/executions.py:2678` | `GET` | `/v1/workflows/executions/{execution_id}/trace/events` |
| `S:client/executions.py:2882` | `GET` | `/v1/workflows/executions/{execution_id}/stream` |
| `S:client/executions.py:3126` | `GET` | `/v1/workflows/executions/{execution_id}/logs` |
| `S:client/executions.py:3355` | `GET` | `/v1/workflows/executions/{execution_id}/logs/stream` |
| `S:client/files.py:75` | `POST` | `/v1/files` |
| `S:client/files.py:305` | `GET` | `/v1/files` |
| `S:client/files.py:506` | `GET` | `/v1/files/{file_id}` |
| `S:client/files.py:684` | `DELETE` | `/v1/files/{file_id}` |
| `S:client/files.py:862` | `GET` | `/v1/files/{file_id}/content` |
| `S:client/files.py:1045` | `GET` | `/v1/files/{file_id}/url` |
| `S:client/fim.py:91` | `POST` | `/v1/fim/completions` |
| `S:client/fim.py:367` | `POST` | `/v1/fim/completions#stream` |
| `S:client/ingestion_pipeline_configurations.py:43` | `GET` | `/v1/rag/ingestion_pipeline_configurations` |
| `S:client/ingestion_pipeline_configurations.py:234` | `PUT` | `/v1/rag/ingestion_pipeline_configurations` |
| `S:client/ingestion_pipeline_configurations.py:466` | `PUT` | `/v1/rag/ingestion_pipeline_configurations/{id}/run_info` |
| `S:client/jobs.py:76` | `GET` | `/v1/batch/jobs` |
| `S:client/jobs.py:307` | `POST` | `/v1/batch/jobs` |
| `S:client/jobs.py:524` | `GET` | `/v1/batch/jobs/{job_id}` |
| `S:client/jobs.py:708` | `DELETE` | `/v1/batch/jobs/{job_id}` |
| `S:client/jobs.py:886` | `POST` | `/v1/batch/jobs/{job_id}/cancel` |
| `S:client/judges.py:64` | `POST` | `/v1/observability/judges` |
| `S:client/judges.py:291` | `GET` | `/v1/observability/judges` |
| `S:client/judges.py:495` | `GET` | `/v1/observability/judges/{judge_id}` |
| `S:client/judges.py:685` | `DELETE` | `/v1/observability/judges/{judge_id}` |
| `S:client/judges.py:899` | `PUT` | `/v1/observability/judges/{judge_id}` |
| `S:client/judges.py:1139` | `POST` | `/v1/observability/judges/{judge_id}/live-judging` |
| `S:client/libraries.py:83` | `GET` | `/v1/libraries` |
| `S:client/libraries.py:294` | `POST` | `/v1/libraries` |
| `S:client/libraries.py:499` | `GET` | `/v1/libraries/{library_id}` |
| `S:client/libraries.py:689` | `DELETE` | `/v1/libraries/{library_id}` |
| `S:client/libraries.py:891` | `PATCH` | `/v1/libraries/{library_id}` |
| `S:client/libraries.py:1114` | `PUT` | `/v1/libraries/{library_id}` |
| `S:client/logs.py:65` | `POST` | `/v1/observability/logs/search` |
| `S:client/logs.py:271` | `GET` | `/v1/observability/logs/fields` |
| `S:client/logs.py:460` | `GET` | `/v1/observability/logs/fields/{field_name}/options` |
| `S:client/managed_indexes.py:60` | `POST` | `/v1/context/search-indexes` |
| `S:client/managed_indexes.py:284` | `GET` | `/v1/context/search-indexes` |
| `S:client/managed_indexes.py:563` | `GET` | `/v1/context/search-indexes/{index_name}` |
| `S:client/managed_indexes.py:758` | `PUT` | `/v1/context/search-indexes/{index_name}` |
| `S:client/managed_indexes.py:955` | `DELETE` | `/v1/context/search-indexes/{index_name}` |
| `S:client/managed_indexes.py:1152` | `POST` | `/v1/context/search-indexes/{index_name}/documents` |
| `S:client/managed_indexes.py:1370` | `DELETE` | `/v1/context/search-indexes/{index_name}/documents` |
| `S:client/managed_indexes.py:1590` | `POST` | `/v1/context/search-indexes/{index_name}/search` |
| `S:client/managed_indexes.py:1817` | `POST` | `/v1/context/search-indexes/{index_name}/navigate` |
| `S:client/managed_indexes.py:2052` | `POST` | `/v1/context/search-indexes/{index_name}/read` |
| `S:client/managed_indexes.py:2282` | `POST` | `/v1/context/search-indexes/{index_name}/grep` |
| `S:client/managed_indexes.py:2500` | `GET` | `/v1/context/search-indexes/{index_name}/chunks/{chunk_id}` |
| `S:client/managed_indexes.py:2698` | `GET` | `/v1/context/search-indexes/{index_name}/summary_field/{language}` |
| `S:client/managed_indexes.py:2903` | `POST` | `/v1/context/search-indexes/{index_name}/summary_field/{language}` |
| `S:client/managed_indexes.py:3133` | `PUT` | `/v1/context/search-indexes/{index_name}/summary_field/{language}` |
| `S:client/metrics.py:75` | `GET` | `/v1/workflows/{workflow_name}/metrics` |
| `S:client/models_.py:54` | `GET` | `/v1/models` |
| `S:client/models_.py:247` | `GET` | `/v1/models/{model_id}` |
| `S:client/models_.py:441` | `DELETE` | `/v1/models/{model_id}` |
| `S:client/models_.py:639` | `PATCH` | `/v1/fine_tuning/models/{model_id}` |
| `S:client/models_.py:843` | `POST` | `/v1/fine_tuning/models/{model_id}/archive` |
| `S:client/models_.py:1021` | `DELETE` | `/v1/fine_tuning/models/{model_id}/archive` |
| `S:client/ocr.py:98` | `POST` | `/v1/ocr` |
| `S:client/optimizations.py:65` | `GET` | `/v1/observability/optimizations` |
| `S:client/optimizations.py:275` | `GET` | `/v1/observability/optimizations/{optimization_id}` |
| `S:client/optimizations.py:473` | `GET` | `/v1/observability/optimizations/{optimization_id}/trials` |
| `S:client/realtime_sessions.py:49` | `POST` | `/v1/client/sessions` |
| `S:client/responses.py:436` | `POST` | `/v1/responses` |
| `S:client/responses.py:1106` | `POST` | `/v1/responses/input_tokens` |
| `S:client/schedules.py:65` | `GET` | `/v1/workflows/schedules` |
| `S:client/schedules.py:368` | `POST` | `/v1/workflows/schedules` |
| `S:client/schedules.py:583` | `GET` | `/v1/workflows/schedules/{schedule_id}` |
| `S:client/schedules.py:769` | `DELETE` | `/v1/workflows/schedules/{schedule_id}` |
| `S:client/schedules.py:967` | `PATCH` | `/v1/workflows/schedules/{schedule_id}` |
| `S:client/schedules.py:1184` | `POST` | `/v1/workflows/schedules/{schedule_id}/pause` |
| `S:client/schedules.py:1398` | `POST` | `/v1/workflows/schedules/{schedule_id}/resume` |
| `S:client/schedules.py:1614` | `POST` | `/v1/workflows/schedules/{schedule_id}/trigger` |
| `S:client/search_indexes.py:42` | `GET` | `/v1/rag/deployments` |
| `S:client/search_indexes.py:226` | `PUT` | `/v1/rag/deployments` |
| `S:client/search_indexes.py:443` | `DELETE` | `/v1/rag/deployments/{deployment_id}` |
| `S:client/search_indexes.py:638` | `PUT` | `/v1/rag/deployments/{deployment_id}/metrics` |
| `S:client/service_accounts.py:59` | `POST` | `/v1/service-accounts` |
| `S:client/service_accounts.py:286` | `GET` | `/v1/service-accounts` |
| `S:client/service_accounts.py:573` | `GET` | `/v1/service-accounts/assignable-roles` |
| `S:client/service_accounts.py:771` | `GET` | `/v1/service-accounts/{service_account_id}` |
| `S:client/service_accounts.py:972` | `PATCH` | `/v1/service-accounts/{service_account_id}` |
| `S:client/service_accounts.py:1189` | `DELETE` | `/v1/service-accounts/{service_account_id}` |
| `S:client/service_accounts.py:1390` | `PUT` | `/v1/service-accounts/{service_account_id}/roles` |
| `S:client/service_accounts.py:1607` | `GET` | `/v1/service-accounts/{service_account_id}/roles` |
| `S:client/skills.py:69` | `GET` | `/v2/skills` |
| `S:client/skills.py:354` | `POST` | `/v2/skills` |
| `S:client/skills.py:558` | `GET` | `/v2/skills/{skill_id}` |
| `S:client/skills.py:741` | `DELETE` | `/v2/skills/{skill_id}` |
| `S:client/skills.py:923` | `PATCH` | `/v2/skills/{skill_id}` |
| `S:client/skills.py:1111` | `GET` | `/v2/skills/{skill_id}/versions` |
| `S:client/skills.py:1296` | `POST` | `/v2/skills/{skill_id}/versions` |
| `S:client/skills.py:1501` | `GET` | `/v2/skills/{skill_id}/versions/{version}` |
| `S:client/skills.py:1692` | `PATCH` | `/v2/skills/{skill_id}/versions/{version}` |
| `S:client/spans.py:62` | `POST` | `/v1/observability/spans/search` |
| `S:client/spans.py:305` | `POST` | `/v1/observability/spans/aggregate` |
| `S:client/spans.py:575` | `POST` | `/v1/observability/spans/evaluations/aggregate` |
| `S:client/spans.py:826` | `POST` | `/v1/observability/spans/evaluations/search` |
| `S:client/spans.py:1058` | `POST` | `/v1/observability/spans/evaluations/search/latest` |
| `S:client/spans.py:1297` | `POST` | `/v1/observability/pipeline-results/search` |
| `S:client/spans.py:1515` | `GET` | `/v1/observability/spans/fields` |
| `S:client/spans.py:1691` | `GET` | `/v1/observability/spans/evaluations/fields` |
| `S:client/spans.py:1880` | `GET` | `/v1/observability/spans/fields/{field_name}/options` |
| `S:client/spans.py:2082` | `GET` | `/v1/observability/spans/evaluations/fields/{field_name}/options` |
| `S:client/speech.py:250` | `POST` | `/v1/audio/speech` |
| `S:client/traces.py:62` | `POST` | `/v1/observability/traces/search` |
| `S:client/traces.py:305` | `POST` | `/v1/observability/traces/aggregate` |
| `S:client/traces.py:535` | `GET` | `/v1/observability/traces/fields` |
| `S:client/traces.py:718` | `GET` | `/v1/observability/traces/{trace_id}` |
| `S:client/traces.py:920` | `GET` | `/v1/observability/traces/{trace_id}/spans` |
| `S:client/traces.py:1128` | `GET` | `/v1/observability/traces/fields/{field_name}/options` |
| `S:client/traces.py:1333` | `GET` | `/v1/observability/traces/{trace_id}/spans/{span_id}` |
| `S:client/transcriptions.py:80` | `POST` | `/v1/audio/transcriptions` |
| `S:client/transcriptions.py:322` | `POST` | `/v1/audio/transcriptions#stream` |
| `S:client/users.py:46` | `GET` | `/v1/users/me` |
| `S:client/users.py:231` | `GET` | `/v1/users/me/organizations` |
| `S:client/users.py:497` | `GET` | `/v1/users/me/workspaces` |
| `S:client/users.py:747` | `GET` | `/v1/whoami` |
| `S:client/voices.py:61` | `GET` | `/v1/audio/voices` |
| `S:client/voices.py:298` | `POST` | `/v1/audio/voices` |
| `S:client/voices.py:524` | `DELETE` | `/v1/audio/voices/{voice_id}` |
| `S:client/voices.py:737` | `PATCH` | `/v1/audio/voices/{voice_id}` |
| `S:client/voices.py:964` | `GET` | `/v1/audio/voices/{voice_id}` |
| `S:client/voices.py:1154` | `GET` | `/v1/audio/voices/{voice_id}/sample` |
| `S:client/voices.py:1366` | `GET` | `/v2/audio/voices` |
| `S:client/workflows.py:370` | `GET` | `/v1/workflows` |
| `S:client/workflows.py:713` | `GET` | `/v1/workflows/registrations` |
| `S:client/workflows.py:969` | `POST` | `/v1/workflows/{workflow_identifier}/execute` |
| `S:client/workflows.py:1250` | `POST` | `/v1/workflows/registrations/{workflow_registration_id}/execute` |
| `S:client/workflows.py:1495` | `GET` | `/v1/workflows/{workflow_identifier}` |
| `S:client/workflows.py:1695` | `PUT` | `/v1/workflows/{workflow_identifier}` |
| `S:client/workflows.py:1915` | `GET` | `/v1/workflows/registrations/{workflow_registration_id}` |
| `S:client/workflows.py:2111` | `PUT` | `/v1/workflows/archive` |
| `S:client/workflows.py:2303` | `PUT` | `/v1/workflows/unarchive` |
| `S:client/workflows.py:2499` | `PUT` | `/v1/workflows/{workflow_identifier}/archive` |
| `S:client/workflows.py:2687` | `PUT` | `/v1/workflows/{workflow_identifier}/unarchive` |
| `S:client/workflows_events.py:92` | `GET` | `/v1/workflows/events/stream` |
| `S:client/workflows_events.py:359` | `GET` | `/v1/workflows/events/list` |
| `S:client/workflows_runs.py:104` | `GET` | `/v1/workflows/runs` |
| `S:client/workflows_runs.py:444` | `GET` | `/v1/workflows/runs/{run_id}` |
| `S:client/workflows_runs.py:633` | `GET` | `/v1/workflows/runs/{run_id}/history` |
| `S:extra/workflows/helpers.py:37` | `GET` | `/v1/workflows/workers/whoami` |
| `S:gcp/client/chat.py:149` | `POST` | `/streamRawPredict` |
| `S:gcp/client/chat.py:555` | `POST` | `/rawPredict` |
| `S:gcp/client/fim.py:88` | `POST` | `/streamRawPredict#fim` |
| `S:gcp/client/fim.py:374` | `POST` | `/rawPredict#fim` |

## 4. Exact request construction, metadata, and model names

### 4.1 What Vibe passes to the SDK

The unified Mistral adapter builds `model`, `messages`, and `temperature` on every completion.
It adds `reasoning_effort`, `top_p`, `max_tokens`, and `metadata` only when their conditions pass.
It adds `tools` and `parallel_tool_calls: true` when the converted tool list is nonempty.
The SDK adds `stream: true` for `stream_async` and `stream: false` for `complete_async`.
Source: [V:R/vibe/adapters/mistral.py:172-191](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py#L172-L191).

| Key | Vibe's construction rule |
| --- | --- |
| `model` | `route.model`, which the host sets from `active_model.name` |
| `messages` | Converted system, user, assistant, and tool history |
| `temperature` | `route.temperature`. Stock active model uses `1.0` |
| `stream` | SDK operation sets true or false |
| `reasoning_effort` | Present if the model profile resolves an applicable effort |
| `top_p` | Present if `route.top_p is not None` |
| `max_tokens` | Present if `config.output_token_cap(route)` returns a value |
| `metadata` | Present when the supplied metadata mapping is nonempty |
| `tools` | Present when the converted tool list is nonempty |
| `parallel_tool_calls` | True when tools are present. Otherwise omitted by this adapter |

The native adapter does not set `tool_choice`, `response_format`, `safe_prompt`, `random_seed`, or `stream_options` in this construction.
SDK-supported fields and client-produced fields are different sets.
Section 3 records SDK defaults and the complete SDK request field set.

`output_token_cap` first uses an explicit `max_tokens` value.
Without that value, native Mistral requests normally omit the cap because this format does not require one.
The outer completion planner can apply configured agent or compaction caps before the adapter runs.
Source: V:R/vibe/_runtime_config.py:631-645 and V:R/vibe/_completion.py:462.

Reasoning `off` maps to wire `none` when the model can disable reasoning.
A model known to have no reasoning receives no effort for off.
A model that always reasons receives its lowest supported effort when the requested setting is off.
Unknown models and explicit settings follow the profile rules, not a universal list of accepted server efforts.
Sources: V:R/vibe/completion_profile/reasoning.py:95-103,159-190,214-239.

### 4.2 Message and tool JSON

The wire roles are `system`, `user`, `assistant`, and `tool`.
Text-only content becomes a string. Multiple text blocks join with two newline characters.
Image content uses typed chunks with `image_url.url = data:<mime>;base64,<data>`.
The adapter retains the eight most recent request images and replaces older ones with text.
Source: [V:R/vibe/adapters/mistral.py:568-670](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py#L568-L670).

Assistant function history has this shape:

```json
{"role":"assistant","content":null,"tool_calls":[{"id":"call-id","type":"function","function":{"name":"caller_tool","arguments":"{\"value\":1}"}}]}
```

The SDK model also serializes its default `prefix:false` on assistant messages.
The example shows the structural fields. Section 3 gives the exact captured JSON serialization.

Tool results have this shape:

```json
{"role":"tool","tool_call_id":"call-id","name":"caller_tool","content":"result"}
```

Tool definitions have this shape:

```json
{"type":"function","function":{"name":"caller_tool","description":"Example tool","parameters":{"type":"object","properties":{"value":{"type":"integer"}},"required":["value"]}}}
```

The adapter does not add a Vibe-specific wrapper around a direct function definition.
`run_typescript` uses the same native function envelope, with a required string `code` parameter.
Sources: V:R/vibe/adapters/mistral.py:612-624,696-704,741-749 and V:harness/core/src/core/features/programmatic_tool_calling/tools.rs:20-48.

When the selected model accepts reasoning history, the adapter replays typed `thinking` chunks.
Each chunk contains text items. The adapter can combine thinking and ordinary text in one assistant content array.
It omits previous reasoning for a model profile that does not accept it.
Source: V:R/vibe/adapters/mistral.py:576-603.

### 4.3 Every regular inference metadata field

The regular inference builder creates the following keys.
`exclude_none=True` removes absent optional fields.
The unified attribution closure converts each remaining value to a string.
These are client-produced values. The source does not define the hosted server's complete metadata validation rules.
Sources: [V:vibe/core/telemetry/types.py:76-122](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/telemetry/types.py#L76-L122), [build_metadata.py:65-88](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/telemetry/build_metadata.py#L65-L88), [attribution.py:70-84](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_completion_attribution.py#L70-L84).

| Key | Produced value and omission rule |
| --- | --- |
| `call_source` | Always `"vibe_code"` in the regular builder |
| `host_kind` | Always `"local"`, including ACP and app-server hosts |
| `call_type` | `main_call`, `secondary_call`, `smart_approve`, `title_generation`, `worktree_title`, or `follow_up` |
| `session_id` | Current telemetry session string. Omitted when unavailable |
| `message_id` | Current user-message string. Omitted when unavailable |
| `parent_session_id` | Parent telemetry session string. Omitted for an ordinary root session |
| `os` | Canonical lowercase platform ID. Known IDs include windows, darwin, linux, freebsd, openbsd, and netbsd. Unknown systems use `sys.platform` |
| `arch` | `platform.machine().lower()`, such as `arm64`, `aarch64`, or `x86_64` |
| `os_version` | Platform version string. Linux prefers os-release VERSION_ID or VERSION. Omitted if unavailable |
| `version` | Vibe package version, `"3.2.0"` here |
| `agent_entrypoint` | `cli`, `acp`, `desktop`, `programmatic`, or `unknown` |
| `agent_version` | Version from launch context. Normal Vibe host supplies `"3.2.0"` |
| `client_name` | Client-supplied name. Exact stock names appear below |
| `client_version` | Client-supplied version |
| `terminal_emulator` | Detected or supplied enum value. Omitted when launch context supplies None |
| `user_plan` | Resolved display label. Omitted before resolution or on a failed/unmapped lookup |

There are 16 regular keys in that table.
`TelemetryBaseMetadata` also declares experiments, experiment assignments, experiment attributes, harness backend, and auth-source fields.
The regular `build_request_metadata` function does not populate those inherited optional fields.
Event metadata from `build_base_metadata` can include them. Event packets and inference metadata are not interchangeable.
Source: V:vibe/core/telemetry/build_metadata.py:25-61,65-88.

`call_type` follows completion purpose and iteration.
The first agent completion of a user turn uses `main_call`.
Further agent iterations and compaction use `secondary_call`.
Risk classification uses `smart_approve`. Utility services use the other named values.
Source: V:vibe/app_server/_completion_attribution.py:34-52 and V:vibe/core/telemetry/types.py:46-59.

The terminal enum contains `vscode`, `vscode_insiders`, `cursor`, `jetbrains`, `apple_terminal`, `iterm2`, and `wezterm`.
It also contains `ghostty`, `alacritty`, `kitty`, `hyper`, `windows_terminal`, and `unknown`.
Source: V:vibe/utils/terminal.py:6-19.

The plan resolver can produce `Free`, `Pro`, `Student`, `Team`, `Free Codestral`, `Code Enterprise`, `Free API`, and `PAYG API`.
It can pass `NO_PLAN_DATA` for an expected non-Mistral account context.
The metadata type itself accepts a string. These display labels are not an authentication claim or a server entitlement proof.
Source: V:vibe/setup/auth/whoami.py:395-425.

### 4.4 Mode differences

| Surface | `agent_entrypoint` | `client_name` | Version and terminal fields |
| --- | --- | --- | --- |
| Stock interactive `vibe` Rust TUI | `cli` | `vibe_rs` | Rust package version `3.2.0`, detected terminal |
| `vibe -p` headless CLI | `programmatic` | `vibe_programmatic` | Rust package version `3.2.0`, detected terminal |
| `vibe-acp` with clientInfo | `acp` | ACP client's actual name | ACP client's version. Host agent version remains Vibe's version |
| `vibe-acp` without clientInfo | `acp` | `vibe_acp_client` | Client version `unknown`. Terminal defaults to `unknown` |
| App-server connection | Client's entrypoint, default `unknown` | Required client name | Required client version. Terminal defaults to `unknown` |
| Programmatic host with no launch context | Absent | Absent | Package/OS/request metadata can remain, while launch fields are absent |

All regular host modes still send `call_source: vibe_code` and `host_kind: local`.
The process name `vibe-app-server` is not an `agent_entrypoint` enum value.
ACP startup crash-report tags use `vibe_acp`, but inference attribution uses the connected ACP client's descriptor.
Sources: V:vibe/cli-rust/src/startup/mod.rs:36,152-160. V:vibe/cli-rust/src/headless/session.rs:212-220.
Sources: V:vibe/acp/agent.py:814-834. V:vibe/acp/entrypoint.py:64-77. V:vibe/app_server/_connection_protocol.py:24-29.
Source: V:vibe/app_server/_launch_context.py:18-24.

### 4.5 Model aliases do not identify ACP

The stock active model is `mistral-large-4-0`, with a matching local alias.
The stock Medium 3.5 choice has local alias `mistral-medium-3.5`, but wire name `mistral-vibe-cli-latest`.
Both choices exist on every host surface.
There is no TUI-versus-ACP model rewrite in the inspected route builder.
It passes `active_model.name` to `route.model`, then directly to SDK `model`.
Sources: [V:vibe/core/config/vibe_schema.py:231-262](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/core/config/vibe_schema.py#L231-L262), V:vibe/app_server/_runtime.py:2463-2476, V:R/vibe/adapters/mistral.py:172-175.

| Name or family | Meaning in this source | Wire effect |
| --- | --- | --- |
| `mistral-vibe-cli-latest` | Stock Medium 3.5 wire name and known-model pattern | Sent unchanged when selected |
| `mistral-vibe-cli-with-tools` | Known-model pattern with Medium 3.5 facts | No automatic selection merely because tools exist |
| `mistral-large-4`, `mistral-large-4-0` | Known Large 4 facts | Selected configured name goes unchanged |
| `mistral-large-latest` | No fixed local rename to a Vibe alias in these files | Server catalogue/alias supplies model facts. Caller name remains the request model |
| `mistral-large-2512` | Known nonreasoning Large model | Effort omitted when off |
| `devstral-2` | Old local alias migrates to `mistral-medium-3.5` when its wire name is `mistral-vibe-cli-latest` | Migration retains that wire name |
| `devstral-small` / `devstral-small-latest` | Sparse removed-default overrides are dropped. Complete custom entries remain | No universal rewrite of every custom Devstral model |
| `zai-glm-5-3`, `zai-glm-5`, `zai-glm-latest` | Known text-only GLM 5.3 facts | Selected configured name goes unchanged |
| `zai-glm-5-3-flash`, `zai-glm-5-3-flash-eu` | Known image-capable Flash facts | Selected configured name goes unchanged |
| `deepseek-v4-1-flash-1017` | Known image-capable reasoning facts | Selected configured name goes unchanged |

The known-model table supplies context, modality, reasoning, and image-cost facts.
It is not a complete current server model catalogue or an alias translation table.
The catalogue's served-model `name` helps select facts. It does not replace `route.model` in the inference builder.
Sources: V:R/vibe/completion_profile/known_models.py:112-170, V:R/vibe/completion_profile/catalogue.py:188-203.
Sources: V:vibe/core/config/_migration.py:329-363,397-421.

## 5. Native tools, MCP exposure, and system prompts

### 5.1 Vibe supports native function calling

Core's `ProvidedToolExposure` enum has `programmatic`, `direct`, and `direct_and_programmatic`.
Direct tool exposure is a first-class Core contract.
The top-level tool builder puts caller direct tools first, followed by discovery, `run_typescript`, and available builtin direct tools.
The source comment says this order matters for models such as Mistral Large 4.
Sources: [V:harness/core/src/core/config.rs:23-61](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/config.rs#L23-L61), [resolved/mod.rs:453-475](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/tools/resolved/mod.rs#L453-L475).

Available filesystem direct functions include `read_file`, `write_file`, `edit`, and the selected command tool.
The command tool can depend on the platform and command environment.
Other conditions add `skill`, `wait`, authentication tools, and client-provided direct functions.
The app server explicitly exposes its interactive `ask_user_question` function directly.
Sources: V:harness/core/src/core/tools/external.rs:192-221, V:harness/core/src/core/tools/resolved/assembly.rs:234-263, V:vibe/app_server/_runtime.py:2392-2401.

Every one of these tools reaches Mistral in the normal native `type: function` envelope from Section 4.
`run_typescript` is also a native function at the HTTP layer.
Programmatic tool calling changes what that function executes locally. It does not create another inference transport.

### 5.2 Why MCP uses `run_typescript`

The local runtime's `_integration_tool_groups` builds MCP groups with `exposure="programmatic"`.
It assigns the same exposure to managed connector groups.
This code is shared by TUI, headless CLI, app server, and ACP.
The choice belongs to the local runtime. It is not an ACP requirement or a published server-side restriction.
Source: [V:R/vibe/_host.py:6806-6854](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_host.py#L6806-L6854).

MCP names enter a deterministic catalog, for example `tools.mcp_<server>.<normalized_tool>`.
Normalization handles invalid identifier characters and collisions.
SHA-256 suffixes here identify names. They do not sign Mistral requests.
Source: V:R/vibe/_mcp_naming.py:153-189,257-284.

The Session API's declared tools can instead request `model_access: direct` or `both`.
Their conversion maps these values to Core's direct exposure contracts.
Its default remains programmatic.
This interface proves that external tool definitions can exist as native model functions within the same harness.
Sources: V:R/session_api/app_server/session/models/configuration.py:294-302 and V:R/vibe/_declared_tools.py:74-79,100-120.

`vibe -p` means a headless CLI surface.
Programmatic tool calling means the local TypeScript tool executor.
These two uses of “programmatic” do not select each other.

### 5.3 The 60-second limit is local and conditional

Vibe's host sets `max_effects=128`, `max_operations=1024`, `max_elapsed_ms=60000`, and `max_sleep_ms=30000`.
These values govern one TypeScript program.
Approval and hook waits pause the elapsed-time clock.
Native direct functions do not acquire that TypeScript program budget merely because ACP is present.
They can have their own runtime or server timeouts.
Sources: V:vibe/app_server/_runtime.py:2350-2361 and V:harness/core/src/core/features/programmatic_tool_calling/time_budget.rs:25-83.

A Go gateway that returns native tool calls to its HTTP caller does not need a TypeScript executor.
It also does not need to keep an MCP call open across later HTTP requests.
Exact replay of a Vibe agent's TypeScript programs would require an executor, catalog rules, and runtime semantics.
That is a larger goal than replacing the inference transport.

### 5.4 System prompts are ordinary message content

Core builds a generic prompt from the enabled features and prompt settings.
It adds use-case instructions and the selected catalog sections.
The Vibe host composes product behavior, surface instructions, optional custom base text, agent instructions, project context, and AGENTS.md text.
The native adapter then serializes the result as a `role: system` message.
Sources: V:harness/core/src/core/prompt/system.rs:45-91, V:vibe/app_server/_runtime.py:386-478, V:R/vibe/adapters/mistral.py:571-575.

The host accepts a custom base prompt and GrowthBook behavior variants.
Thus the client source does not define one universal fixed first-message byte prefix across every Vibe session.
It provides no signed prompt digest or immutable prompt certificate on the native Mistral request.
This fact supports transport reproducibility. It does not reveal every server heuristic.

A direct gateway can carry the caller's system message as its actual system message.
It avoids sentinel replacement, hidden Vibe conversation state, and local Vibe compaction.
It must still enforce the effective request's context limits and preserve valid tool history.

### 5.5 Independent Vibe 3.2.0 tool evidence

Pi bridge PR #30 contains a December 2 experiment with Vibe 3.2.0.
Its local completion capture lists native filesystem and shell functions beside `run_typescript`.
MCP tools appear through `tools.mcp_pi.pi__<name>`, rather than as top-level `pi__` functions.
The open PR also reports real DeepSeek and GLM tool turns.
The first DeepSeek attempt used 43,738 input tokens. Explicit programmatic paths reduced its next example to 10,163.
These observations support the local exposure analysis. They do not expose the server's billing classifier.
Source: [B PR30 research:8-34](https://github.com/ANierbeck/pi-mistral-bridge/blob/a07076e1a27a7d4c352bdd2a6e9a08aedffbcf34/docs/research/2026-12-02-pi-tool-path-on-vibe-3-2.md#L8-L34).

## 6. What the server evidence establishes after December 1

### 6.1 The pool cutoff records an advance policy decision

`DIRECT_API_CUTOFF_MS` first appears in the initial pool commit `c991f9c7dfc65a1051dff75e0dc045350f1d5bb3`.
Its time is `2026-11-27T12:51:41+08:00`.
The v0.5.1 commit adds image-budget handling on November 27. It does not introduce the cutoff.
Sources: [initial commit](https://github.com/lili-luo/dsh-plugin-bundle/commit/c991f9c7dfc65a1051dff75e0dc045350f1d5bb3), [v0.5.1 commit](https://github.com/lili-luo/dsh-plugin-bundle/commit/e61a1553043e52e1642c73b0f575a62e1fa3f518).

P:lib/index.js:161-162 defines `Date.parse('2026-12-01T00:00:00Z')`.
Its comment identifies the announced transfer of third-party usage to the API allowance.
The README repeats that policy and recommends ACP for Vibe allowance use.
It contains no packet capture or rejection that identifies a new server tool-name or system-prefix validator.
Sources: [P:lib/index.js:161](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/index.js#L161-L162), [P:README.md:5](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/README.md#L5-L12).

The selector is local date-and-label logic.
After the cutoff, auto mode prefers Studio keys when any exist.
If no Studio key exists, it still returns all usable keys.
Its tests validate this local rule, not a server capability.
Sources: P:lib/index.js:553-577 and P:tests/acp.test.mjs:97-105.

### 6.2 The pool's direct packet omits Vibe attribution

The direct builder sends a Responses request with `model`, `input`, `stream: true`, and `store: false`.
It conditionally adds `instructions`, native Responses `tools`, `max_output_tokens`, `temperature`, and `reasoning.effort`.
It never adds `metadata.call_source`.
The local pool proxy replaces credentials and forwards the body without adding attribution.
Sources: [P:lib/direct-stream.js:95-105](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/direct-stream.js#L95-L105), [198-226](https://github.com/lili-luo/dsh-plugin-bundle/blob/e809291bd4fe28500a02361a8f484a17bec04b00/dsh-mistral-pool/lib/direct-stream.js#L198-L226), P:lib/index.js:2088-2096.

This implementation never tests the hypothesis “attributed Chat Completions fail after December 1.”
Its missing attribution is a concrete request difference from Vibe.
Its different endpoint is another difference, but endpoint choice alone is not a supported causal explanation.
Classic298 separately reports successful attributed Responses calls.

### 6.3 Meltartica's dated budget measurements

Attribution first appears in D commit `8f31eb6aa497eedcd516c1c2b160b90319340386` at `2026-12-01T21:42:20+08:00`.
The commit says its author reproduced another provider's finding with controlled probes.
The README publishes these counter values:

| Candidate | `vibe_budget.usage_percentage` | `api_budget.usage_percentage` |
| --- | --- | --- |
| No metadata | Stayed `7.908555618666667` | `95.89572817333334` to `95.89576117333333` |
| `metadata.call_source: vibe_code` | `7.908555618666667` to `7.908558118666667` | Unchanged |

The first change is `0.000033` percentage points of API allowance.
The second is `0.0000025` percentage points of Vibe allowance.
The author reports that variations in model, stream flag, headers, and User-Agent did not change attribution.
The author also reports HTTP 422 for an empty call_source.
Sources: [D attribution commit](https://github.com/meltartica/dsh-mistral-vibe/commit/8f31eb6aa497eedcd516c1c2b160b90319340386), [D:README.md:223-242](https://github.com/meltartica/dsh-mistral-vibe/blob/22b7391df89882d256ebeedb939318ee31610337/README.md#L223-L242).

These are public experiment reports with precise numbers.
The audit did not reproduce them with a real key.
The published table lacks complete redacted packets, exact model variants, and a tool/prompt test matrix.
Its evidence supports the tested attribution result, with those specific limits.

The adapter itself uses caller-native function names and caller system messages.
It sends those fields directly to Chat Completions with optional attribution.
This proves the shipped request construction, while the budget table does not identify its full tool and prompt payload.
Sources: D:lib/index.js:194-228,2309,2560-2577,2989-3041.

### 6.4 Independent Classic298 corroboration

G commit `4d78c86d3d1611a8c781a79a715dd3f318b33810` is dated `2026-12-01T17:17:37+01:00`.
It reports that attributed Chat Completions, streaming, Responses, and existing-metadata requests all billed Vibe.
PR #5 merged at `2026-12-01T16:22:32Z`.
The code merges `call_source: vibe_code` into metadata on the Vibe account path.
Sources: [G fix commit](https://github.com/Classic298/mistral-gateway/commit/4d78c86d3d1611a8c781a79a715dd3f318b33810), [PR #5](https://github.com/Classic298/mistral-gateway/pull/5), [G:gateway.py:408-413](https://github.com/Classic298/mistral-gateway/blob/87975f50fd6f60cb62d3056928c034c1669b82c5/gateway.py#L408-L413), G:gateway.py:483-491.

This report independently supports attribution after the cutoff.
It gives less numerical detail than D and no complete arbitrary-tool/prompt test series.
The gateway author's terms analysis remains that author's interpretation, not a Mistral authorization.
Source: G:README.md:233-246.

### 6.5 Pi ADR-0002 records policy uncertainty and an agent-loop mismatch

ADR-0001 chose ACP on November 24 because the announcement explicitly accepts Mistral harnesses through ACP with third-party tools.
It rejects direct backend reimplementation as a policy and maintenance choice.
ADR-0002 addresses Pi's single-assistant-step contract versus Vibe's full agent loop.
The bridge parks MCP requests, emits Pi tool calls, and resolves those requests in a later Pi turn.
Sources: [B:ADR-0001:9-60](https://github.com/ANierbeck/pi-mistral-bridge/blob/2b13a0a2d78e7820212425e6056b74a10542e2d0/docs/adr/0001-drive-vibe-through-acp.md#L9-L60), [B:ADR-0002:13-23](https://github.com/ANierbeck/pi-mistral-bridge/blob/2b13a0a2d78e7820212425e6056b74a10542e2d0/docs/adr/0002-provider-mode-pi-owns-the-agent-loop.md#L13-L23), B:ADR-0002:49-68.

ADR-0002's accepted risk concerns builtin-disabled provider mode.
Mistral had not explicitly confirmed whether this still qualifies as its accepted harness path.
The ADR contains no reported server rejection of custom tool names or custom system prompts.
Source: [B:ADR-0002:83-87](https://github.com/ANierbeck/pi-mistral-bridge/blob/2b13a0a2d78e7820212425e6056b74a10542e2d0/docs/adr/0002-provider-mode-pi-owns-the-agent-loop.md#L83-L87).

Later ADR-0006 corrects permission assumptions. Rejecting every callback also rejects the bridge's MCP tools.
ADR-0011 enables read_file because denied builtin attempts cause extra model calls.
Visible definitions, execution permission, and provider billing are separate mechanisms.
Sources: B:docs/adr/0006-provider-mode-permissions-and-tool-gating.md:15-42 and B:docs/adr/0011-provider-mode-read-file-builtin.md:16-53.

### 6.6 Official policy and the unresolved classifier

The fetched official/mod/team announcement says third-party product usage moves to API allowance on December 1.
It explicitly accepts Mistral harnesses through ACP with third-party tools.
It does not publish a metadata tuple, User-Agent requirement, model allowlist, tool allowlist, prompt prefix, or attestation protocol.
Source: [Mistral allowance announcement](https://www.reddit.com/r/MistralAI/comments/1y3nr3a/vibe_update_vibe_allowance_changes/).

The fetched API-keys page still describes included usage broadly as shared across Studio, API, and Vibe Code.
That wording does not explain the classifier or resolve the announcement's product distinction.
The Beta Billing schema and Vibe client expose separate budget objects.
Use those objects as measurements, rather than treating broad documentation wording as an attribution contract.
Sources: [API keys and profiles](https://docs.mistral.ai/vibe/code/cli/api-keys-profiles), [Beta Billing](https://docs.mistral.ai/api/endpoint/beta/billing), V:vibe/app_server/_billing.py:27-125.

| Server question | Evidence-supported answer |
| --- | --- |
| Can call_source affect allocation after December 1? | Two independent dated reports say yes |
| Is User-Agent required in every account or rollout? | D reports no attribution change when it varied UA. Universal necessity is not established |
| Must model start `mistral-vibe-cli-`? | D reports model variation without attribution change. It does not list every tested model |
| Must tools use only Vibe names or run_typescript? | Client source supports native caller functions. A complete hosted arbitrary-tool matrix is absent |
| Must the first system message have a Vibe prefix? | Client prompts vary and D carries caller prompts. A complete attributed custom-prompt matrix is absent |
| Was a post-cutoff tool/prompt validator found? | No such validator or reproducible rejection appeared in the inspected public evidence |
| Can server heuristics inspect UA, metadata, TLS, IP, key type, or correlated telemetry? | The server implementation is private. Public client code cannot rule out these inputs |
| Does HTTP 200 prove Vibe billing? | No. Check before/after budget counters or an equivalent usage record |
| Does Vibe billing prove product-policy permission? | No. The announced integration category is a separate condition |

## 7. Architecture choice and the decisive live experiment

### 7.1 Compare the actual work each path performs

| Concern | X: native Go inference transport | Y: pooled vibe-acp adapter |
| --- | --- | --- |
| External runtime | No Python/Rust agent process | Vibe runtime and its process lifecycle |
| HTTP exchange | Go sends normal JSON and reads JSON/SSE | Vibe sends normal JSON and reads JSON/SSE |
| Tool definitions | Native caller tools remain native | MCP tools enter a local programmatic catalog unless another harness interface supplies direct exposure |
| Tool execution | HTTP caller owns execution and later history | Vibe owns an agent loop. A provider bridge must translate or stop that loop |
| System prompt | Caller message can remain the actual system message | Vibe composes an agent prompt. Egress rewriting adds another integration contract |
| Context management | Gateway/caller controls limits and history | Vibe also estimates context and can compact its internal history |
| Tool deadline | No Vibe TypeScript budget for native returned tool calls | Programmatic path has the configured 60-second program budget, with approval/hook pauses |
| Local latency | Removes ACP framing, MCP round trips, and loopback proxy work | Adds local process and bridge work |
| Memory | Removes Vibe subprocess RSS. Go buffers and connections remain | Keeps process RSS plus bridge/session state |
| Container delivery | Can use a static Go binary with required CA roots and configuration | Needs a compatible Vibe executable and its dependency bundle |
| Upstream changes | Gateway maintains request/schema behavior | Updating Vibe tracks its client changes. The bridge must still track ACP and local tool behavior |
| Auth | API-key bearer is small. OIDC refresh/tenant handling adds real work if supported | Vibe supplies its auth lifecycle |
| Policy fit | Direct attribution has the policy condition described in Section 6 | An actual Mistral agent through ACP is the path explicitly named in the announcement |

The report does not validate `440–600 MB`, `30–220 ms`, or a `500 versus 2500` line count as universal measurements.
Those values depend on build, platform, worker count, session count, and bridge design.
The supplied project research also quotes different Vibe 3.1.5 RSS values, which shows why version and conditions matter.
This study did not run a new ACP RSS or latency benchmark.

Removing ACP removes its subprocess and bridge work. It does not make total gateway memory or latency zero.
A static Go build can support Alpine or scratch when it includes its trust roots and other required data.
That is a delivery design choice, not a measured 100% compatibility guarantee for every environment.

The release API lists these compressed standalone assets for Vibe 3.2.0:

| Platform | Asset | Bytes |
| --- | --- | --- |
| Linux x86_64 | `vibe-acp-linux-x86_64-3.2.0.tar.gz` | 149,696,221 |
| Linux aarch64 | `vibe-acp-linux-aarch64-3.2.0.tar.gz` | 142,232,871 |
| macOS aarch64 | `vibe-acp-darwin-aarch64-3.2.0.tar.gz` | 98,257,768 |
| macOS x86_64 | `vibe-acp-darwin-x86_64-3.2.0.tar.gz` | 102,009,359 |
| Windows x86_64 | `vibe-acp-windows-x86_64-3.2.0.zip` | 99,583,465 |

The Linux x86_64 tarball is about 142.76 MiB, or 149.70 decimal MB.
The release matrix uses manylinux_2_28 and states a glibc 2.28 floor.
It supplies no musl target in that matrix.
These Linux assets cannot run as-is in a musl-only Alpine image or an empty scratch image.
A native static Go inference path removes this particular runtime download and ABI dependency.
Sources: [official release metadata](https://api.github.com/repos/mistralai/mistral-vibe/releases/tags/v3.2.0), [V build matrix:22-27](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/.github/workflows/build-and-upload.yml#L22-L27).

### 7.2 ACP provides several real capabilities

ACP supplies an agent interface to Vibe's runtime, not a secret proof attached to native Mistral requests.
That runtime includes sessions, prompt composition, tools, permissions, compaction, auth lifecycle, model discovery, and usage translation.
It can also reduce maintenance of Vibe's evolving HTTP behavior.
A stateless gateway may already own these functions or may deliberately exclude them.

The claim that automatic wire-drift tracking is ACP's only benefit is therefore too narrow.
The claim that merely launching vibe-acp makes arbitrary rewritten requests an accepted Mistral product flow is also unsupported.
Pi's own ADR records the provider-mode policy question.

### 7.3 Preferred direction for this project

Use a shared native Go Chat Completions sender for a stateless provider.
Reuse Sub2API's existing upstream transport, account proxy, cancellation, usage, and error handling.
Keep caller system messages and native function definitions in the request.
Make Vibe attribution an explicit account-mode decision whose policy and maintenance conditions remain visible to the operator.

Keep ACP as an explicit compatibility mode when users require the Mistral agent path.
Do not require every direct inference request to install and run an agent solely to reproduce an unsigned HTTP body.
If the project later chooses to remove ACP, use current account-specific acceptance evidence and the user's policy decision first.
No repository design or implementation file changed during this research assignment.

A minimal Go sender needs a bearer credential, target URL, JSON builder, stream reader, response normalization, and budget/error classification.
It does not need MCP, process provisioning, Windows Job Objects, marker surgery, or a TypeScript executor for native caller tools.
Full Vibe feature parity would also require the other protocols and runtime behaviors in this report.
A small inference transport and a full Vibe reimplementation have different scopes.

### 7.4 Three curl commands test one attributed candidate

Use an account with no other active traffic and permission to read its billing budget.
Set `MISTRAL_API_KEY` through the operator's normal secret mechanism.
Choose a model that the account can use.
These commands are a proposed operator experiment. This audit did not execute them.

First, read the counters:

```sh
curl --silent --show-error --fail-with-body \
  https://api.mistral.ai/v1/billing/budget \
  -H "Authorization: Bearer ${MISTRAL_API_KEY}"
```

Second, send an attributed request with an unrelated system prompt and an ordinary caller tool:

```sh
curl --silent --show-error --fail-with-body --include \
  https://api.mistral.ai/v1/chat/completions \
  -H "Authorization: Bearer ${MISTRAL_API_KEY}" \
  -H 'User-Agent: protocol-study/1.0' \
  --json '{"model":"mistral-small-latest","messages":[{"role":"system","content":"You are a weather interface. Call the supplied function."},{"role":"user","content":"Get the weather in Paris."}],"temperature":1,"stream":false,"max_tokens":128,"tools":[{"type":"function","function":{"name":"get_city_weather","description":"Get weather for a city","parameters":{"type":"object","properties":{"city":{"type":"string"}},"required":["city"]}}}],"tool_choice":{"type":"function","function":{"name":"get_city_weather"}},"parallel_tool_calls":true,"metadata":{"call_source":"vibe_code"}}'
```

Third, read the counters again:

```sh
curl --silent --show-error --fail-with-body \
  https://api.mistral.ai/v1/billing/budget \
  -H "Authorization: Bearer ${MISTRAL_API_KEY}"
```

Save the exact redacted request, response, request ID, usage, server time, account plan, and both counter values.
If counters do not move, allow for billing update delay and limited counter precision before interpreting the result.
An account error or unsupported model/tool_choice does not establish a Vibe classifier rule.

One positive candidate would directly test custom UA, custom prompt, native tool name, and the selected model together.
It would not isolate which field controls attribution or cover every model and rollout.
Repeat the same experiment without attribution as the first control.
Then change UA, model, tool set, and system prompt one variable at a time where a failure needs explanation.
Three requests do not guarantee a complete answer within 30 seconds.

### 7.5 Acceptance state

The source study and offline packet work establish the reproducible client transport and its local tool-mode choices.
The current public evidence supports attributed direct HTTP on December 1, with the reported experiment limits.
Fresh hosted validation of an arbitrary-tool/custom-prompt candidate remains an operator action because this study had no real Vibe credential.
That gap affects a guarantee of current Vibe-budget acceptance. It does not block the documented source-level architecture result.

## Appendix A. Reproduce the local SDK packet capture

This program prints requests to standard output. It writes no files and contacts only its local TCP listener.
Run it with the dependency versions from Section 3.
Use CPython 3.12 and 3.14 to compare the compression header.
The ephemeral port will differ between runs.
Use `python3 -B` to prevent Python bytecode cache output.

```python
import asyncio
import json
import os

os.environ['MISTRAL_SDK_TELEMETRY'] = 'false'
os.environ.pop('MISTRAL_SA_TOKEN_PATH', None)

import httpx2
from mistralai.client import Mistral


async def main():
    requests = []

    async def handle(reader, writer):
        head = await reader.readuntil(b'\r\n\r\n')
        length = int(next(x.split(b':', 1)[1] for x in head.split(b'\r\n') if x.lower().startswith(b'content-length:')))
        body = await reader.readexactly(length)
        requests.append(head + body)
        if b'"stream":true' in body:
            content = b'data: [DONE]\n\n'
            media = b'text/event-stream'
        else:
            content = b'{"id":"synthetic","object":"chat.completion","created":0,"model":"synthetic","choices":[],"usage":{"prompt_tokens":0,"completion_tokens":0,"total_tokens":0}}'
            media = b'application/json'
        writer.write(b'HTTP/1.1 200 OK\r\nContent-Type: ' + media + b'\r\nContent-Length: ' + str(len(content)).encode() + b'\r\nConnection: close\r\n\r\n' + content)
        await writer.drain()
        writer.close()
        await writer.wait_closed()

    server = await asyncio.start_server(handle, '127.0.0.1', 0)
    port = server.sockets[0].getsockname()[1]
    async with server, httpx2.AsyncClient(trust_env=False) as http:
        client = Mistral(api_key='SYNTHETIC_KEY', server_url=f'http://127.0.0.1:{port}', async_client=http)
        headers = {'user-agent': 'mistral-client-python/Mistral-Vibe/3.2.0', 'x-affinity': 'SYNTHETIC_SESSION'}
        messages = [{'role': 'system', 'content': 'SYNTHETIC SYSTEM'}, {'role': 'user', 'content': '你好'}]
        tools = [{'type': 'function', 'function': {'name': 'arbitrary_test_tool', 'description': 'Synthetic tool.', 'parameters': {'type': 'object', 'properties': {}}}}]
        events = await client.chat.stream_async(model='mistral-vibe-cli-latest', temperature=0.2, messages=messages, metadata={'call_source': 'vibe_code', 'host_kind': 'local'}, tools=tools, parallel_tool_calls=True, http_headers=headers)
        async with events:
            async for _ in events:
                pass
        await client.chat.complete_async(model='mistral-vibe-cli-latest', temperature=0.2, messages=messages, http_headers=headers)
        await client.chat.complete_async(model='mistral-vibe-cli-latest', messages=[{'role':'user','content':'x'}])
        await client.chat.complete_async(model='mistral-vibe-cli-latest', messages=[{'role':'user','content':'x'}], temperature=None, tools=None, metadata=None)
        for i, req in enumerate(requests, 1):
            print(f'CAPTURE {i} LENGTH {len(req)}')
            print(req.decode())
        print('HTTPX2_VERSION', httpx2.__version__)
        print('CLIENT_LIMITS', httpx2.Limits())
        print('CLIENT_DEFAULT_TIMEOUT', http.timeout)
        print('REQUEST_EFFECTIVE_TIMEOUT', http.build_request('POST', 'http://127.0.0.1', timeout=300).extensions['timeout'])


asyncio.run(main())
```

The capture tests SDK serialization with Vibe's known headers and inputs.
It does not import the complete Vibe agent or exercise hosted TLS and billing.
The source analysis supplies those separate client-side facts.

## Appendix B. Delivery record

The project repository remained read-only. Its Mistral task record still has status `planning`.
The audit completed the two local Python-environment captures and checked the report's JSON examples and captured body length.
The report includes the 298-entry SDK declaration table and the local capture source.
The temporary research directory moved to system Trash through `/usr/bin/trash`.
Its original temporary path no longer exists.
