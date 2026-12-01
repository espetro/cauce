# HTTP API

Every surface of cauce reads the same TTL cache: the web UI, this HTTP API, and the MCP server.
A search issued by any of them warms the cache for the others.

The API is JSON over HTTP, loopback by default (`http://127.0.0.1:4479`).
A public instance such as <https://cauce.fyi> exposes the same routes behind rate limiting and an optional operator token.

Machine-readable discovery lives at `/.well-known/` on the instance; the [API catalog](https://cauce.fyi/.well-known/api-catalog) is the machine index of what follows.

## Search

### `GET /api/search`

The canonical search. Fanned out across every configured engine, merged and ranked.

| Parameter     | Type    | Default | Notes                                                                                              |
| ------------- | ------- | ------- | -------------------------------------------------------------------------------------------------- |
| `q`           | string  | —       | Required. The query.                                                                                |
| `page`        | integer | `1`     | Page number.                                                                                        |
| `lang`        | string  | —       | Language hint passed to the engines.                                                                |
| `time_range`  | string  | —       | One of `day`, `week`, `month`, `year`.                                                              |
| `safesearch`  | string  | `moderate` | `off`, `moderate` or `strict`. The numeric form `0`/`1`/`2` is accepted too.                    |
| `engines`     | string  | —       | Comma-separated engine pin, e.g. `engines=replay,ddgs`. A pin naming an unconfigured engine is 400; no configured engines at all is 503. |

```bash
curl -sS 'http://127.0.0.1:4479/api/search?q=rust+async+tokio&engines=replay'
```

The response is the canonical `SearchResponse`:

```json
{
  "query": "rust async tokio",
  "results": [
    {
      "url": "https://tokio.rs/",
      "title": "Tokio - An asynchronous runtime for Rust",
      "snippet": "A runtime for writing reliable asynchronous applications with Rust.",
      "engine": "ddgs",
      "published": null,
      "score": 0.0324
    }
  ],
  "meta": {
    "source": "network",
    "engines_used": [
      {
        "engine": "ddgs",
        "status": "ok",
        "latency_ms": 210,
        "result_count": 8
      }
    ],
    "engines_skipped": [],
    "deadline_hit": false,
    "hedged": false,
    "elapsed_ms": 214,
    "request_id": "0192c1f0-6f7a-7c1e-8b3a-2f6d0a91c4e7"
  }
}
```

`meta.source` says where the rows came from: `"network"`, or `{"cache": {tier, age_s, ttl_s, stale}}` for a hit on the shared TTL cache.
A tier-2 (lexical) or tier-3 (semantic) cache hit also carries `matched_query`.
A stale serve (`stale: true`) happened because the upstream failed and the expired row was better than an error.

### `GET /api/search/stream`

The same search as Server-Sent Events: one `results` frame per engine as it completes, then a terminal `meta` or `error` frame.
Use it when you want the first rows before the whole fan-out is done.

```bash
curl -sSN 'http://127.0.0.1:4479/api/search/stream?q=rust+async+tokio'
```

Each `results` frame is one engine's raw batch (pre-merge); every row carries a `key`, the normalised URL the page dedupes on.
The terminal `meta` frame is the shared `SearchMeta` plus `order`, the final merged ranking as dedupe keys.

```text
event: results
data: {"engine":"ddgs","results":[{"key":"tokio.rs/","url":"https://tokio.rs/","title":"Tokio","snippet":"...","engine":"ddgs","published":null,"score":0.03}],"elapsed_ms":210}

event: meta
data: {"source":"network","engines_used":[],"engines_skipped":[],"deadline_hit":false,"hedged":false,"elapsed_ms":214,"request_id":"0192c1f0-6f7a-7c1e-8b3a-2f6d0a91c4e7","order":["tokio.rs/"]}
```

Failures after the stream opens are terminal `error` events; request-parameter errors answer with their real HTTP status before the stream starts.

## Grounded answers

### `POST /api/answer`

Runs the answer loop and streams it as Server-Sent Events.
Requires the `ai` feature (on by default).

```bash
curl -sSN -X POST http://127.0.0.1:4479/api/answer \
  -H 'Content-Type: application/json' \
  -d '{"q":"What is Tokio?"}'
```

The body is JSON:

| Field             | Type    | Notes                                                                                                    |
| ----------------- | ------- | -------------------------------------------------------------------------------------------------------- |
| `q`               | string  | Required. The question.                                                                                    |
| `context_results` | array   | Optional. The result set you already have. Selecting it runs a single-turn assist that never re-fetches.     |
| `history`         | array   | Optional. Prior completed user/assistant turns, oldest first. Mutually exclusive with `context_results`.    |
| `thread_id`       | uuid    | Optional. Selects server-side persistence; echoed back on the terminal `done` frame.                         |
| `ai`              | object  | Optional. Per-request provider override (BYOK). Needs `ai.allow_user_keys` on the instance.                 |

The stream is a sequence of typed frames (`data: {"type": ...}`):

| Frame     | Payload                                                                   |
| --------- | ------------------------------------------------------------------------- |
| `step`    | One tool call of the loop: `tool`, `query`, `label`.                        |
| `delta`   | A chunk of the answer as it is written: `text`.                             |
| `sources` | The cited evidence: `sources` (`url`, `title`, `snippet`, `engine` each).    |
| `done`    | The terminal frame: `answer` (markdown), `html` (rendered), `confidence`, `model`, `related_questions`, `cached`, `request_id`. |
| `error`   | `message`, plus `retry_after_s` on provider rate limits.                    |

## Suggestions

### `GET /api/suggest`

Frecency-ranked completions for a prefix.
The response is the OpenSearch suggestions shape (`application/x-suggestions+json`): a two-element array of the term and its completions.

```bash
curl -sS 'http://127.0.0.1:4479/api/suggest?q=rus'
```

```json
["rus", ["rust async", "rust tokio", "rustls"]]
```

## Threads

Saved follow-up conversations. A thread is owner-scoped: a public instance never serves another user's thread.

| Route                      | Method   | Notes                                       |
| -------------------------- | -------- | ------------------------------------------- |
| `/api/threads`             | `GET`    | List the caller's threads.                  |
| `/api/threads/{id}`        | `GET`    | Hydrate one thread.                         |
| `/api/threads/{id}`        | `DELETE` | Delete one thread.                          |

## Cache

| Route                 | Method   | Notes                                            |
| --------------------- | -------- | ------------------------------------------------ |
| `/api/cache`          | `GET`    | Cache stats snapshot.                            |
| `/api/cache`          | `DELETE` | Bulk invalidate (`?expired=true` or `?all=true`). |
| `/api/cache/{key}`    | `GET`    | One entry.                                       |
| `/api/cache/{key}`    | `DELETE` | Invalidate one entry.                            |

The bulk delete takes exactly one of the two flags; both or neither is a 400.

The whole cache surface is operator-only on a public instance:

```bash
curl -sS -X DELETE 'http://127.0.0.1:4479/api/cache?expired=true' \
  -H 'Authorization: Bearer <admin-token>'
```

## Engines and configuration

| Route                          | Method   | Notes                              |
| ------------------------------ | -------- | ---------------------------------- |
| `/api/engines`                 | `GET`    | Configured engines and their state. |
| `/api/engines/{id}/reset`      | `POST`   | Reset an engine's circuit breaker.  |
| `/api/engines/{id}/enable`     | `POST`   | Enable an engine.                   |
| `/api/engines/{id}/disable`    | `POST`   | Disable an engine.                  |
| `/api/config`                  | `GET`    | Read the instance config.           |
| `/api/config`                  | `PUT`    | Update the instance config.         |

These are operator surfaces: on a public instance they need `Authorization: Bearer <admin-token>`, and on a local instance they are open (the loopback binding is the guard).

## Instance and health

| Route                     | Method | Notes                                                          |
| ------------------------- | ------ | -------------------------------------------------------------- |
| `/health`                 | `GET`  | Liveness plus a summary of the running instance.                |
| `/metrics`                | `GET`  | Prometheus-format metrics (operator-only on a public instance).  |
| `/api/capabilities`       | `GET`  | Which features are compiled in and which gates are open.         |
| `/api/instance`           | `GET`  | Instance identity and mode.                                      |
| `/api/stats`              | `GET`  | Usage counters (operator-only on a public instance).             |
| `/api/report`             | `GET`  | A redacted diagnostics bundle (see [reporting](reporting/)).      |

## Errors

Errors carry a stable machine code:

```json
{
  "error": {
    "code": "unknown_engines",
    "message": "unknown engine ids: [bing]; configured engines: [ddgs, wikipedia]",
    "request_id": "0192c1f0-6f7a-7c1e-8b3a-2f6d0a91c4e7"
  }
}
```

| Status | Code              | When                                                         |
| ------ | ----------------- | ------------------------------------------------------------ |
| 400    | `bad_request`     | A missing or malformed parameter.                             |
| 400    | `unknown_engines` | The `engines` pin names an engine that is not configured.     |
| 401    | `unauthorized`    | An operator route without a valid admin token.                |
| 403    | `forbidden`       | A per-request override the instance does not allow.             |
| 404    | `not_found`       | No such route or resource.                                    |
| 429    | `rate_limited`    | Over the rate limit or the daily-answer budget.                |
| 502    | `upstream_failed` | Every engine in the fan-out failed.                            |
| 503    | `no_engines`      | No engine is configured at all.                               |
| 503    | `breaker_open`    | Every configured engine has an open circuit breaker.           |
| 503    | `ai_disabled`     | The `ai` feature is off on this instance.                     |

A 429 carries a `Retry-After` header with the seconds to wait.

Every response echoes the request id in the `X-Request-Id` header, so an error can be correlated with the server log.

## See also

- [Agent wiring](agents/) — the MCP server, the same search under a different wire shape.
- [Reporting](reporting/) — the diagnostics bundle `GET /api/report` produces.
