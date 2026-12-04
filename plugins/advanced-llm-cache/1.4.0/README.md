# Advanced LLM Cache Plugin (Enterprise)

Enterprise-grade LLM response caching with distributed backends, advanced observability, failover mode, hierarchical TTL policies, audit logging, and cost-based caching rules.

## Overview

The Advanced LLM Cache Plugin extends the community LLM Cache Plugin with enterprise features designed for production deployments at scale. It requires a valid enterprise license with the `feature_advanced_llm_cache` entitlement.

Version 1.3.0 requires AI Studio 2.3.0 or later. See [CHANGELOG.md](CHANGELOG.md).

## Features

### Core Features (Inherited from Community)
- Deterministic cache key generation from request components
- Prompt normalization for improved hit rates
- Namespace isolation (api_key, user_id, app_id, org_id)
- LRU eviction when cache is full
- Streaming response caching and replay
- Edge-to-control statistics aggregation

### Keys and vendors

The exact key covers the namespace, the LLM (ID and vendor), the vendor path after the route slug, the model, and the prompt: messages including tool calls, tool results and non-text blocks, the system prompt, tools, temperature, and other answer-shaping fields (Gemini `generationConfig`, OpenAI Responses `input`/`instructions`, Bedrock Converse `inferenceConfig`, `toolConfig`, `additionalModelRequestFields`, `guardrailConfig`, ...). The same prompt sent to two LLMs or two models is cached twice. `/llm/rest/`, `/llm/stream/` and `/llm/call/` share entries for the same LLM and path. Version 1.3.0 added the LLM and path to the key, so upgrading starts with an empty cache.

The model, streaming flag and token usage are read with the Plugin SDK helpers (`RequestModel`, `IsStreamingRequest`, `ResponseUsage`), so Bedrock's model in the `/model/{modelId}/` path (including escaped ARNs) and its camelCase usage are handled.

Bedrock specifics:
- Only Converse answers are cached. A body without `output`, or a response with `X-Amzn-ErrorType`, is an error and is never cached.
- `converse-stream` requests bypass the cache (no lookup, no store): their AWS eventstream answer cannot be replayed yet. A cached `/converse` answer is never served to a `/converse-stream` request.

A streamed response whose status is not 2xx is never cached, for any vendor.

### Enterprise Features

#### Distributed Cache Backends
- **Redis** (single node and cluster mode)
- **In-Memory** (with enterprise metrics)
- Pluggable interface for additional backends

#### Failover Mode
- Serve stale cached responses when LLM upstream is unavailable
- Configurable stale TTL (how long past expiry to keep entries)
- `X-Cache-Stale` header indicates failover response

#### Hierarchical TTL Policy
- Token cost-based TTL rules (expensive responses cached longer)
- Endpoint-based TTL rules (different TTL per route)
- User tier-based TTL rules (premium users get longer cache)
- Configurable rule priority

#### Fine-Grained Bypass Rules
- Minimum/maximum token thresholds
- Bypass by model family (e.g., skip caching for opus models)
- Bypass by user tier (e.g., no cache for free tier)
- Bypass by regulatory classification (PII, HIPAA)
- Bypass on high cache load (>90% full)

#### Cost-Based Caching
- Only cache responses above token threshold
- Serve from cache when user is over budget
- Endpoint prioritization for caching

#### Audit Logging
- Log cache hits, misses, bypasses, failovers
- Output to stdout, file, or syslog
- Content redaction for compliance
- Syslog facility configuration

#### Semantic Caching
- After an exact-match miss, the last user message is embedded and compared with cached prompts
- Hits only within the same partition: app namespace, vendor, LLM endpoint, model, system prompt, earlier turns, tools, output settings (`response_format`, `max_tokens`, ...), temperature and embedding model
- Skips requests where a similar-prompt answer is unsafe: tool calls and results, images/files, conversations deeper than `max_user_turns`, and (optionally) declared tools or high temperatures
- Any OpenAI-compatible embeddings endpoint (OpenAI, Azure OpenAI, Ollama, vLLM, TEI, LiteLLM)
- Vector index in memory, or in Redis with the query engine (Redis 8+, Redis Stack, or a managed Redis with search) when the Redis backend is used
- Hard-token guard (on by default): a similar prompt whose IDs, numbers or negation differ is not a hit
- Fails open: embedding or search errors fall back to a normal miss
- Per-request (`X-Cache: exact-only`) and per-app opt-out

#### Advanced Observability
- Latency histograms (p50, p90, p99) for GET/SET operations
- Per-namespace statistics
- Backend health monitoring
- Real-time dashboard

## Configuration

### Basic Configuration

```json
{
  "enabled": true,
  "ttl_seconds": 3600,
  "max_entry_size_kb": 2048,
  "max_cache_size_mb": 256,
  "namespaces": ["api_key"],
  "normalize_prompts": true,
  "cache_streaming_responses": true
}
```

### Redis Backend

```json
{
  "backend": {
    "type": "redis",
    "redis": {
      "address": "localhost:6379",
      "password": "your-password",
      "db": 0,
      "tls_enabled": false,
      "pool_size": 10,
      "key_prefix": "llm-cache:"
    }
  }
}
```

With `tls_enabled: true`, the plugin connects to Redis over TLS 1.2+ and verifies the server certificate against the system trust store. This covers both the cache and the semantic vector index. Before 1.2.2 the setting was ignored, and the cache connected in plaintext. `tls_insecure: true` skips certificate verification. It logs a security warning every time a connection is set up, and should only be used for testing.

**Enter the Redis password itself, not a `$SECRET/` reference.** AI Studio resolves `$SECRET/` references only in top-level configuration values, and `backend.redis.password` is nested, so the plugin receives the reference text as the password, in AI Studio and on edges. Redis then refuses it (`WRONGPASS`), and the plugin keeps serving from a per-process in-memory cache: requests still work, but the cache is not shared. From 1.3.2 that fallback is reported (see [When Redis cannot be used](#when-redis-cannot-be-used)). The password field is masked in the configuration form.

Before 1.2.2 the configuration form and this README used `database`, `cluster_addresses` and `tls_skip_verify`, which the plugin ignored (it parses `db`, `cluster_addrs` and `tls_insecure`): the database was always 0, cluster mode had no node addresses, and verification stayed on. `database` and `cluster_addresses` are still accepted, and the current names win when a config has both. **`tls_skip_verify` stays ignored**, so an upgrade never turns verification off by itself: a config that sets it to `true` logs a warning, and only `tls_insecure` disables verification. The form's sharding settings, read/write timeouts and cost rules were never used by the plugin and have been removed.

### When Redis cannot be used

If the Redis backend is configured but the plugin cannot connect to it, the plugin does not stop caching and does not fail requests: it serves from a per-process memory cache. That cache is not shared between AI Studio and the edges or between edge instances, so hit rates drop and each instance pays for its own misses. Until 1.3.2 nothing said so: health answered `memory, healthy`.

From 1.3.2 the fallback is visible, per instance:

| Where | What it shows |
|---|---|
| Health page, `getBackendHealth` RPC | `"status": "degraded"`, `"healthy": false`, `configured_backend`, `active_backend`, `backend_label` (`memory (fallback from redis)`), `fallback_reason`, and `error` with the same reason. `healthy` is true only when the configured backend is in use and answers |
| Scheduled health check (every 5 minutes) | Recorded as unhealthy with the reason, so the history shows when the fallback began |
| Configuration page | "In use: memory (fallback from redis)" on the Backend section, and a notice with the reason. It is the state of AI Studio's own plugin instance |
| Cache Dashboard (aggregated view) | A notice listing each edge instance that reports a fallback, with its reason. Edges report it with their statistics, so an edge appears within a reporting interval |
| Log, on AI Studio and on each edge | One warning when the fallback starts or its reason changes: `cache backend redis is configured but not in use; serving from a per-process memory cache ...`. One line when it ends: `cache backend redis is in use again` |
| Responses | `X-Cache-Backend: memory`, as before |

The reason tells the common causes apart, and never contains the password or credentials from a URL:

- `Redis refused the password ...`: a wrong password, or a `$SECRET/` or `$ENV/` reference in `backend.redis.password` (not resolved there, see above);
- `the Redis server's TLS certificate is not trusted`;
- `the connection was closed during set-up, as when TLS is switched on at one end only`: plain TCP against a TLS port, or `tls_enabled` against a plain port;
- `the Redis server cannot be reached`: refused, timed out or no such host.

**Recovery needs no manual step.** While in fallback the plugin tries Redis again every 30 seconds and switches to it when it answers; entries cached in memory meanwhile are dropped. Saving a corrected configuration switches at once.

### Redis Cluster Mode

```json
{
  "backend": {
    "type": "redis",
    "redis": {
      "cluster_mode": true,
      "cluster_addrs": [
        "redis-1:6379",
        "redis-2:6379",
        "redis-3:6379"
      ],
      "password": "your-password"
    }
  }
}
```

### Failover Mode

```json
{
  "failover": {
    "enabled": true,
    "max_stale_seconds": 3600,
    "mark_stale_header": true,
    "stale_header_name": "X-Cache-Stale"
  }
}
```

### Semantic Caching

```json
{
  "semantic": {
    "enabled": true,
    "threshold": 0.95,
    "max_user_turns": 1,
    "skip_when_tools": true,
    "max_temperature": 1.0,
    "max_text_chars": 8000,
    "max_vectors": 100000,
    "hard_token_guard": true,
    "hard_token_debug": false,
    "embedder": {
      "provider": "openai",
      "base_url": "https://api.openai.com/v1",
      "api_key": "sk-...",
      "model": "text-embedding-3-small",
      "dimensions": 1536,
      "timeout_ms": 3000
    }
  }
}
```

- `threshold` is cosine similarity (0.5 to 1.0; higher is stricter). Start at 0.95 and lower it only after checking hits in the audit log.
- For Azure OpenAI set `api_version`; the key is then sent as `api-key`. For Ollama use `"base_url": "http://ollama:11434/v1"` with, for example, `nomic-embed-text` (768 dimensions).
- The API key is redacted in `getConfig`/`getFullConfig`. A redacted key is kept on save only while `base_url` is unchanged.
- With the Redis backend, vectors live in the same Redis in one index per embedding model (`<key_prefix>vecidx:<id>`). Plain Redis 7 without the query engine and Redis cluster mode are not supported: semantic caching reports the error in `getBackendHealth` and exact caching keeps working.
- Apps can opt out with metadata `"semantic_cache": "off"` (Cache Settings page) and requests with `X-Cache: exact-only`.

- `timeout_ms` (default 3000) bounds the embedding on the request path; on timeout the request continues as a normal miss. The first embedding of a new plugin process also opens the provider connection (about 1.4 s to OpenAI), so the embedder is warmed up in the background whenever semantic caching is (re)configured. A prompt whose lookup embedding still times out is embedded again in the background, with a longer timeout and at most 4 at a time, so its response is indexed anyway.

Response headers on a hit: `X-Cache-Status: HIT`, `X-Cache-Match: exact|semantic`, and for semantic hits `X-Cache-Similarity`. Older gateways drop these on the OpenAI-compatible endpoints (`/ai/{slug}/v1/...` and the unified `/v1` ingress) and only the vendor-native `/llm/call/...` endpoints carry them; current gateways relay them on all three.

#### Hard-token guard

Embeddings score "refund charge ch_1001" and "refund charge ch_2002" as near
duplicates. The hard-token guard (`hard_token_guard`, default `true`) stops
those from being served each other's answers. From the same text that is
embedded (the last user message), it extracts:

- **identifiers**: tokens that mix letters and digits, `xx_`/`xxx_` prefixed
  tokens (`ch_...`, `cus_...`), UUIDs and long hex. Case-sensitive.
- **numbers**: integers and decimals, canonicalised so `4,500`, `4500` and
  `4500.00` are the same and `.5` is `0.5`. A currency symbol or code stays
  part of the token (`$4500`, `USD4500`).
- **negation**: `not`, `no`, `never`, `n't` contractions (also typed without
  the apostrophe, like `dont`), `cannot`, `without`, `none`, `nor`. Counted,
  not positioned.

Unicode tag characters, zero-width characters and bidi controls are removed
and the text is NFKC-normalised first, so they cannot hide a token or make
two different tokens look the same.

Each vector is stored with one fingerprint per category. A candidate above
the threshold is a hit only when all three fingerprints match the prompt's;
otherwise the request goes to the LLM and the response is cached as usual.
The reject reason is the first category that differs, in the order
`negation`, `identifier`, `number`. A vector indexed before 1.4.0 has no
fingerprints and is rejected with `no_fingerprint` until its TTL ends.
Exact-match hits are not affected.

Rejects are counted by reason under `semantic.rejected` in `getMetrics` (also
counted as semantic misses), summed across edges in Studio, and shown on the
dashboard as Semantic Rejects. With audit logging on and `log_cache_misses`
set, each reject is the request's one `cache_miss` event: `cache_key` is the
request's own key, and the metadata holds `match=semantic_rejected`,
`reject_reason`, `similarity` and the rejected entry's key as
`candidate_key`. A rejected candidate is never fetched from the cache
backend. `audit.redact_keys` shortens `candidate_key` like `cache_key`, and
`audit.redact_content` (on by default) drops the debug tokens described below.

Fingerprints are SHA-256 hashes salted with the partition, so the prompt's IDs
and amounts are not added to the cache backend in plain text. This is
obfuscation against casual reads, not protection against someone who can read
the backend: the cached responses are stored in plain text anyway, and short
tokens can be guessed.

`hard_token_debug` (default `false`) also stores each prompt's raw tokens with
its vector and adds the prompt's tokens to reject audit events, plus the
candidate's when that record was also written in debug mode. The audit tokens
are only written when `audit.redact_content` is off. **Customer IDs
and amounts are then stored in the cache backend.** Use it to investigate
rejects, then turn it off; records written meanwhile keep their raw tokens
until they are rewritten or expire.

Limits:

- Negation is English only.
- The guard turns some correct hits into misses (same question, a different
  incidental number or ID). That is intended: a miss costs one LLM call, a
  wrong hit returns another customer's answer.
- Only the best candidate is checked. When it is rejected, a lower-ranked
  candidate whose tokens match is not tried.
- Word order, direction and units are not hard tokens: "Convert 10 miles to
  km" and "Convert 10 km to miles" have the same tokens (see below).

Config validation warns (it never refuses the save) when the guard is off,
when `hard_token_debug` is on and when `skip_when_tools` is off. The warnings
show on the Configuration page; a config set through the Studio API is not
warned about.

**`skip_when_tools: false` replays tool calls.** A semantic hit returns the
cached response as is, including its `tool_calls` and their arguments. With
tools allowed, a prompt naming another order or account can be answered with
a tool call for the cached one. Keep the guard on if you turn this off; it
rejects prompts whose IDs and amounts differ, but tool arguments derived from
anything else (names, words) are still replayed.

**Know the failure mode before enabling it.** Embeddings capture topic, not
word order or direction. Measured with `nomic-embed-text`:

| Prompt pair | Cosine similarity |
|---|---|
| "How do I reset my password?" / "how can I reset my password" | 0.982 |
| "What is the capital of France?" / "What's France's capital city?" | 0.964 |
| "Convert 10 miles to km" / "Convert 10 km to miles" | **0.984** |
| "How do I reset my password?" / "How do I reset my username?" | 0.815 |
| "What is the capital of France?" / "What is the capital of Germany?" | 0.768 |

The unit-conversion pair scores higher than a genuine paraphrase, so no
threshold separates them. Its numbers and words are the same, so the
hard-token guard does not separate them either: it would be served the other
direction's answer. What the guard does and does not cover:

| Prompts differ in | Guard | Example |
|---|---|---|
| IDs (charge, order, account) | Rejected (`identifier`) | "refund ch_1001" / "refund ch_2002" |
| Amounts and other numbers | Rejected (`number`) | "refund 4500 cents" / "refund 450 cents" |
| English negation | Rejected (`negation`) | "refund the order" / "do not refund the order" |
| Word order, direction, units | Not detected | "10 miles to km" / "10 km to miles" |
| Names and other words | Not detected | "reset my password" / "reset my username" (left to the threshold) |
| Negation in other languages | Not detected | "nicht erstatten" / "erstatten" |

Enable semantic caching for FAQ-style traffic (support bots, documentation Q&A),
opt out apps whose prompts differ by order, direction or wording that the guard
does not cover, and review `X-Cache-Similarity` / audit `match=semantic` and
`match=semantic_rejected` events after rollout. Scores differ between embedding
models, so re-check the threshold when you change model.

### Hierarchical TTL Policy

```json
{
  "ttl_policy": {
    "enabled": true,
    "priority": ["user_tier", "endpoint", "token_cost"],
    "token_cost_rules": [
      {"min_tokens": 1000, "max_tokens": 0, "ttl_seconds": 7200},
      {"min_tokens": 500, "max_tokens": 999, "ttl_seconds": 3600},
      {"min_tokens": 0, "max_tokens": 499, "ttl_seconds": 1800}
    ],
    "endpoint_rules": [
      {"path_pattern": "/v1/chat/completions", "ttl_seconds": 3600},
      {"path_pattern": "/v1/embeddings", "ttl_seconds": 86400}
    ],
    "user_tier_rules": [
      {"tier": "enterprise", "ttl_seconds": 7200},
      {"tier": "pro", "ttl_seconds": 3600},
      {"tier": "free", "ttl_seconds": 1800}
    ]
  }
}
```

### Bypass Rules

```json
{
  "bypass_rules": {
    "min_tokens_to_cache": 100,
    "max_tokens_to_cache": 50000,
    "bypass_model_families": ["gpt-4-turbo", "claude-3-opus"],
    "bypass_user_tiers": ["free"],
    "bypass_regulatory_classes": ["pii", "hipaa"],
    "bypass_on_high_load": true
  }
}
```

### Audit Logging

```json
{
  "audit": {
    "enabled": true,
    "log_cache_hits": true,
    "log_cache_misses": true,
    "log_bypass": true,
    "log_failover": true,
    "output_type": "syslog",
    "syslog_address": "localhost:514",
    "syslog_facility": "local0",
    "redact_content": true,
    "redact_keys": false
  }
}
```

With `output_type: "file"`, the audit file is created with mode `0600` (owner read/write only). A file created 0644 by an earlier version is tightened to 0600 when the plugin opens it.

## Plugin Order

An LLM's plugins run in one order, the order of the LLM's plugin list. `pre_auth` plugins run before any `post_auth` plugin, and each `post_auth` plugin gets the body the previous one returned. A `post_auth` block (a cache hit, a 429, a firewall block) answers at once: later plugins, request filters and every response hook are skipped for that request. On `/ai/`, `/v1/`, routers and `/anthropic/` the chain runs on the gateway's internal `/llm/call/` hop, once per failover attempt, on the vendor's native body.

Recommended `post_auth` order: LLM Firewall (when it runs in `post_auth`), this cache, Rate Limiter, Prompt Compressor, LLM Load Balancer.

- **Put the cache before the Prompt Compressor.** Exact keys then come from the client's body, and the semantic layer embeds what the client wrote, so changing a compression policy does not empty the cache. Hits never reach the compressor and are not in its savings. With the compressor first, keys come from the compressed body: identical requests under one policy still hit, but each policy change starts the cache again.
- **An entry stored while compression was enforcing holds the model's answer to the compressed prompt.** It is served for the same client body until it expires, including to a client that sent `X-Tyk-Compression: off`, which bypasses compression, not the cache. To get a fresh, uncompressed answer, send `X-Cache: bypass` as well.
- **Cache hits are not rate limited** when the cache comes before the Rate Limiter.
- An entry does not keep the response headers other plugins set about the original request (`X-Tyk-Compression*`, `X-RateLimit-*`, `X-LB-*`, `Server-Timing`, request IDs), because those plugins do not run for a hit.
- Microgateway edges managed by AI Studio follow the order set on the LLM from AI Studio 2.3. Older edges run an LLM's plugins in the order the plugins were installed.

## License Validation

The plugin validates enterprise license at initialization:
- Checks `license_valid` metadata from context
- Verifies `feature_advanced_llm_cache` entitlement
- Falls back to community features if license is invalid

### Graceful Degradation

When enterprise license is not available:
- Backend falls back to in-memory only
- Enterprise metrics are disabled
- Failover mode is disabled
- Audit logging is disabled
- UI shows "Community" license badge

## Dashboard

The enterprise dashboard includes:
- Real-time hit/miss/bypass statistics
- Failover and stale serve counts
- Semantic hits, semantic match rate and semantic rejects (by reason)
- Latency percentiles (p50/p90/p99)
- Per-namespace statistics table
- Backend health status indicator
- Cache entry browser
- Configuration overview

## API Endpoints (RPC)

| Method | Description |
|--------|-------------|
| `getMetrics` | Get cache statistics including enterprise metrics |
| `getConfig` | Get current plugin configuration |
| `getHealth` | Get backend health status |
| `getLicenseStatus` | Check enterprise license status |
| `clearCache` | Clear all cache entries |
| `listEntries` | Browse cache entries (with filters) |
| `deleteEntry` | Delete a specific cache entry |
| `testBackend` | Test backend connectivity |
| `testEmbedder` | Embed a probe string with unsaved embedder settings |

## Service scopes

AI Studio 2.3 and later only let a plugin make the management calls its approved service scopes allow. The plugin declares:

| Scope | Used for |
|-------|----------|
| `apps.read` | Reading Apps for per-app cache settings |
| `apps.write` | Saving per-app cache settings (tier, regulatory class, semantic opt-out) into the App's metadata |
| `kv.readwrite` | Plugin key-value storage |
| `scheduler.manage` | Scheduled backend health check |
| `control.send` | Sending statistics from edge gateways to AI Studio |
| `license.read` | License check |

When upgrading from 1.2.1 or earlier, approve the added `apps.write` scope; without it, saving per-app settings fails.

## Building

```bash
# Build with enterprise tag
go build -tags enterprise -o advanced-llm-cache ./enterprise/plugins/advanced-llm-cache/
```

## Future Enhancements

The following features are planned for future releases:

### Embedding Similarity-Based TTL
- Calculate semantic similarity between cached and new prompts
- Extend TTL for semantically similar requests
- Configurable similarity threshold

### Additional Backends
- **Memcached** - Interface ready, implementation pending
- **DynamoDB** - Interface ready, implementation pending
- **PostgreSQL** - For environments requiring SQL storage

### Per-Namespace Failover
- Enable failover mode per namespace instead of global toggle
- Per-app failover configuration

### Response Transformation
- Transform cached responses before serving
- Add/remove headers based on cache status
- Content modification hooks

### Multi-Region Replication
- Cross-region cache synchronization
- Conflict resolution strategies
- Latency-based routing

### Advanced Analytics
- Cost savings dashboard
- Trend analysis
- Anomaly detection

## Troubleshooting

### Redis Connection Issues
0. Open the Health page or the Configuration page: a plugin that could not connect says so, with the reason ([When Redis cannot be used](#when-redis-cannot-be-used))
1. Check Redis server is running and accessible
2. Verify password and TLS settings
3. Check firewall rules for port access
4. Use `testBackend` RPC to diagnose

### Low Hit Rate
1. Enable `normalize_prompts` for better key matching
2. Review namespace configuration
3. Check bypass rules aren't too aggressive
4. Increase TTL for stable content

### High Latency
1. Check backend health and latency
2. Review max entry size settings
3. Monitor p99 latency in dashboard

## Support

For enterprise support, contact your Tyk account representative or visit the support portal.
