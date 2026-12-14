# W10: Dev speed and extensibility — split the core, add a plugin seam

Iteration: unscheduled on the board (next free iteration after It 7, target 2026-12-29 to
2027-01-11). Priority P1. Parent: `../2026-12-13-dev-speed-and-extensibility.md`.
Index: `README.md`. EPIC: #343. Previous: `wave-8-gemini-ux.md` (W9 was the SPA UI/UX rewrite).

## Goal

Make the Rust inner loop fast enough for daily iteration, and give third-party tools and
services a supported way to extend cauce (engines, agent tools, AI providers, stores)
without forking the core crates.

## Settled inputs

Read `../2026-12-13-dev-speed-and-extensibility.md` first. Key constraints:

- `cauce-core` is 22,740 LoC (48% of workspace `src/`); `cauce-server` is 10,945 LoC.
- `cauce-core` dev-depends on `cauce-agent` and `cauce-engines` (cyclic dev-deps).
- `Store` has 37 async methods (`crates/cauce-core/src/store/mod.rs:942`); `Engine` has 4
  (`crates/cauce-core/src/engine.rs:149`); `ChatProvider` returns
  `mpsc::UnboundedReceiver<AiStreamEvent>` (`crates/cauce-core/src/ai/mod.rs:82`).
- Exec engine protocol v2 (`crates/cauce-engines/src/exec.rs:47-51`) negotiates v2 → v1
  optimistically per child process. Any new protocol version follows the same rule.
- `wasmtime` is NOT yet a dependency. It goes behind a non-default cargo feature
  `plugins-wasm` until its idle RSS cost is measured against the `< 80 MB` full budget.
- No settled wire contract changes without an amendment to the parent plan.

## Exit criteria

1. Touching a wire type or config struct in `cauce-types` / `cauce-config` no longer
   recompiles `reqwest`, `rustls`, `tokio` pipeline code, or `cauce-core` pipeline tests.
2. `cargo test -p cauce-core --lib` compiles only `cauce-core` (no cyclic dev-deps).
3. Measured warm `cargo check -p cauce-server --all-targets` after a leaf-crate edit drops
   from 53.6s to under 15s on this machine, recorded in `.agents/notes/`.
4. A third party can add an engine, an agent tool, or an AI provider via config without
   editing `cauce-core` or `cauce-server`: either out-of-process (exec JSONL, any language)
   or in-process sandboxed (WASM component).
5. `mise run validate` is green on every step and the golden path on `replay` stays green.

## Steps

### W10-01 Build-time baseline, sccache wiring, and target-dir fallback

- Issue #344 · Effort S · Label infra · Team Systems · Branch `v3/w10-01-build-baseline`
- Depends on: —
- Do:
  - Add `scripts/build-bench.sh` that records cold `cargo check --workspace --all-targets`,
    warm `touch crates/cauce-core/src/lib.rs && cargo check -p cauce-server --all-targets`,
    and `cargo test -p cauce-core --lib` wall times into a JSON/markdown table.
  - Document `RUSTC_WRAPPER=sccache` in `mise.toml` `[tasks.dev]` / `[tasks.test]` (or a
    `.cargo/config.toml.example` checked into the repo) without hardcoding machine paths.
  - Make the gitignored `.cargo/config.toml` target-dir failure mode obvious: if the
    configured `target-dir` parent is missing or unwritable, fail fast with a message
    telling the developer to unset `target-dir` or mount the volume.
  - Add a non-gating CI job (or extend the existing CI workflow) that runs
    `scripts/build-bench.sh` and uploads the timings as an artifact.
- Acceptance:
  - `scripts/build-bench.sh` runs on a clean checkout and prints the three timings.
  - `mise run validate` green; no change to release profile or binary size.
- Follow-up: W10-02.

### W10-02 Split `cauce-types` and `cauce-config` out of `cauce-core`

- Issue #345 · Effort L · Label infra · Team Systems · Branch `v3/w10-02-split-types-config`
- Depends on: W10-01
- Do:
  - Create `crates/cauce-types` (MPL-2.0): pure wire/domain types (`request.rs`,
    `response.rs`, `cache.rs` key types, `engine.rs` `SearchResult`/`EngineError`/`Tier`,
    `store/` row types and `Store`/`StoreError`, `ai/` `ChatRequest`/`ChatResponse`/
    `AiStreamEvent`/`ToolSpec`, `report/` row types). Dependencies limited to `serde`,
    `serde_json`, `chrono`, `uuid`, `url`, `thiserror`, `async-trait`, `ts-rs`, `tokio`
    (`sync` only, for `mpsc::UnboundedReceiver` in `ChatProvider`).
  - Create `crates/cauce-config` (MPL-2.0): `config/` (3,692 LoC), TOML/env interpolation,
    `EngineEntry`, `AiConfig`, `StoreTuning`. Depends on `cauce-types`, `serde`, `toml`.
  - Move `reqwest`/`governor` (`http.rs`), `sysinfo`, `metrics.rs`, `health.rs`,
    `admission.rs`, `pipeline/`, `conformance/`, `evals/` out of the leaf path: either keep
    them in `cauce-core` (now depending on `cauce-types` + `cauce-config`) or split
    `cauce-egress` if `http.rs` still drags `reqwest` into `cauce-engines`.
  - Re-export from `cauce-core` (`pub use cauce_types::*;`) so downstream crates migrate
    incrementally without a flag-day rewrite.
- Acceptance:
  - `cargo tree -p cauce-types` contains no `reqwest`, `rustls`, `tokio` `rt`/`net`, or
    `toml`.
  - `cargo check -p cauce-types -p cauce-config` succeeds standalone.
  - `mise run validate` green; golden path green; `build-bench.sh` numbers recorded.
- Follow-up: W10-03.

### W10-03 Split `cauce-pipeline` and break the `cauce-core` dev-dep cycle

- Issue #346 · Effort L · Label infra · Team Systems · Branch `v3/w10-03-split-pipeline`
- Depends on: W10-02
- Do:
  - Move `pipeline/` (3,391 LoC), `admission.rs`, `health.rs`, `metrics.rs` into
    `crates/cauce-pipeline` (or keep in `cauce-core` once the leaf split lands, whichever
    keeps `cargo test -p cauce-core --lib` free of `cauce-agent`/`cauce-engines`).
  - Move the integration tests in `cauce-core` that drive `replay` or `AnswerLoop` into
    `tests/e2e` (or `cauce-pipeline/tests/`), and delete the cyclic dev-dependencies on
    `cauce-agent` and `cauce-engines` from `crates/cauce-core/Cargo.toml:65-68`.
  - Keep the `conformance` feature working for `cauce-store-sqlite` and future `Store` impls.
- Acceptance:
  - `cargo tree -p cauce-core -e normal,dev` shows no dependency on `cauce-agent` or
    `cauce-engines`.
  - `cargo test -p cauce-core --lib` compiles only `cauce-core` and its non-cauce deps.
  - `mise run validate` green; golden path green; `build-bench.sh` warm check < 15s.
- Follow-up: W10-04.

### W10-04 Runtime `Registry` for Store, ChatProvider, ToolExecutor, EngineKind

- Issue #347 · Effort M · Label feature · Team Systems · Branch `v3/w10-04-runtime-registry`
- Depends on: W10-03
- Do:
  - Introduce a `cauce_core::registry::Registry` (or `cauce-plugins::Registry` if kept out
    of core) holding factories for `Store`, `ChatProvider`, `ToolExecutor`, and `Engine`
    runtimes, keyed by config `kind` / `protocol` string.
  - Register the built-ins (`sqlite`, `memory`, `openai`, `anthropic`, `declarative`,
    `exec`, `replay`, `SearchWeb`, `SearchArchive`) at startup in `cauce-cli` instead of
    matching hardcoded enums in `provider_client` (`ai/mod.rs:56`) and `factory.rs:69-111`.
  - Keep `AiProtocol` and `EngineKind` deserializing unknown strings into a `Custom(String)`
    variant (or resolve via registry lookup) so config files can name plugin kinds.
  - Add `[[tools]]` and `[ai] protocol = "..."` config plumbing so registered factories are
    reachable from `cauce.toml`.
- Acceptance:
  - A test-only `ChatProvider` and `ToolExecutor` registered in `Registry` are constructed
    from config and invoked by `AnswerLoop` without editing `cauce-core` or `cauce-server`.
  - Unknown `protocol`/`kind` fails at startup with a message listing registered kinds.
  - `mise run validate` green; golden path green.
- Follow-up: W10-05 and W10-06 (parallelisable).

### W10-05 Exec protocol v3: tool and AI-provider plugins + TS SDK

- Issue #348 · Effort L · Label feature · Team Systems · Branch `v3/w10-05-exec-tools-providers`
- Depends on: W10-04
- Do:
  - Define exec protocol v3 (JSONL over stdio, optimistic downgrade to v2 for engines):
    - `kind: "tool"`: `ToolSpec` handshake on startup, then `ToolCall` → `ToolOutput` lines.
    - `kind: "provider"`: `ChatRequest` → streamed `AiStreamEvent` lines (`delta`, `done`,
      `error`), respecting `budget_ms` and cancellation on stdin close.
  - Implement `ExecToolExecutor` and `ExecChatProvider` in `cauce-plugins` (or
    `cauce-engines`/`cauce-agent` adapters) with `RespawnOnDrop` supervision and the same
    deadline/cancellation semantics as `exec.rs`.
  - Extend `sdk/python/cauce_engine_sdk` (or add `cauce_plugin_sdk`) with `run_tool` and
    `run_provider` helpers.
  - Implement `sdk/ts` (`later/ts-sdk.md`, #69): `defineScraper`, `defineTool`,
    `defineProvider` over the same JSONL protocol, runnable under Node 24 / Bun.
  - Ship one reference plugin per kind (e.g. a `wikipedia` tool or a mock echo provider)
    exercised in e2e.
- Acceptance:
  - Python and TS exec tools appear in `AnswerLoop` and are callable by the model.
  - Python and TS exec providers stream tokens through `/api/answer` SSE.
  - Killing the child mid-stream fails the turn cleanly and respawns on the next call.
  - `mise run validate` green; golden path green.
- Follow-up: W10-07.

### W10-06 `cauce-plugins`: WASM Component Model host (engines + tools)

- Issue #349 · Effort XL · Label feature · Team Systems · Branch `v3/w10-06-wasm-plugins`
- Depends on: W10-04
- Do:
  - Add `crates/cauce-plugins` behind cargo feature `plugins-wasm` (non-default until RSS
    is measured), using `wasmtime` with the Component Model and WASI Preview 2.
  - Define a versioned WIT world `cauce:plugin@0.1.0` exporting `engine` (`search`) and
    `tool` (`spec`, `execute`), importing only `cauce:host/http` (bound to `HttpClient` so
    politeness, token buckets, and egress policy apply) and `cauce:host/log`.
  - Enforce per-call fuel/epoch deadline (`budget`), linear-memory cap, and no direct
    filesystem or socket access.
  - Add `[[plugins]]` config (`path`, `kind`, `enabled`, `tier`, `page_size`, `params`) and
    hot reload via `PUT /api/config`.
  - Measure idle RSS delta of `cauce serve` with `plugins-wasm` enabled and no plugins
    loaded; if it exceeds 10 MB, keep `plugins-wasm` opt-in and document it.
- Acceptance:
  - A Rust-compiled WASM component engine returns results through `SearchPipeline` on
    `replay`-equivalent fixtures, with `cauce engine test` support.
  - A WASM tool is callable from `AnswerLoop`.
  - A guest that loops forever is trapped at its deadline without hanging the server; a
    guest attempting direct network access is denied.
  - `mise run validate` green (with and without `plugins-wasm`); golden path green.
- Follow-up: W10-07.

### W10-07 Plugin-aware MCP tools, discovery metadata, and docs

- Issue #350 · Effort M · Label feature · Team Product Builders · Branch `v3/w10-07-plugin-surfaces`
- Depends on: W10-05, W10-06
- Do:
  - Expose registered plugin tools through MCP (`crates/cauce-server/src/mcp/mod.rs`)
    alongside the built-in `#[tool_router]` tools, with namespaced names
    (`<plugin>__<tool>`) to avoid collisions.
  - Advertise plugin-provided capabilities in `crates/cauce-server/src/discovery.rs`
    (MCP server card, A2A card, api-catalog) from the live `Registry` rather than static
    strings.
  - Document the plugin contract in `docs/plugins.md` (exec v3 JSONL schema, WIT world,
    security model, config examples) and update `docs/api.md` / `AGENTS.md`.
- Acceptance:
  - An exec or WASM tool registered in config is listed by MCP `tools/list` and callable
    via `tools/call`.
  - Discovery endpoints reflect enabled plugins and omit disabled ones.
  - `mise run validate` green; routes-table and golden-path tests green.
- Follow-up: promote `later/ota-engine-registry.md` (#64) if signed remote plugin/spec
  distribution is needed.
