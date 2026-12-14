# Dev speed and extensibility: keep Rust, split the core, add a real plugin seam

Date: 2026-12-13. Parent: `2026-09-21-v3-rust-core.md`. Wave file: `v3/wave-10-dev-speed-and-extensibility.md`. EPIC: #343.
Research: `../notes/2026-12-10-language-migration-assessment.md`. Decisions: `../decisions.md` (2026-12-13).

## Context

Two concerns were raised together:

1. **Development speed in Rust is slow.** Measured on 2026-12-10 on this machine:
   cold `cargo check --workspace --all-targets` = 4m 56s; a one-line `touch` in `cauce-core`
   followed by `cargo check -p cauce-server --all-targets` = 53.6s; `cargo test -p cauce-core --lib`
   = 1m 55s, of which the 126 tests themselves run in 0.49s. Over 99% of the inner loop is
   compile and link.
2. **Extensibility for other tools and services** (extensions, plugins, custom engines,
   providers, tools) must be preserved.

The language-migration assessment concluded that neither `pyscriptc` (v0.10.0) nor `scriptc`
(v0.5.1) is a drop-in replacement today, and that the extensibility gap is a missing plugin
boundary rather than a language problem. This plan acts on both findings without rewriting
the working v3 codebase.

## Settled inputs

Verified against `main` @ `812837c` on 2026-12-13. Do not re-derive.

### 1. Where the compile time comes from

- `cauce-core` is 22,740 lines of `src/` out of 47,046 across the workspace (48%). Its largest
  modules are `ai/` (4,069), `config/` (3,692), `pipeline/` (3,391), `store/` (2,140),
  `conformance/` (2,048), `evals/` (1,329), `report/` (1,028).
- Every crate depends on `cauce-core`, so any edit to `cauce-core` invalidates
  `cauce-agent`, `cauce-store-sqlite`, `cauce-engines`, `cauce-server` and `cauce-cli`.
- `cauce-core/Cargo.toml` pulls `reqwest` (with rustls, http2, socks, stream), `governor`,
  `sysinfo`, `toml`, `pulldown-cmark`, `ammonia` and `ts-rs` into every consumer, even when
  the consumer only needs wire types or `Store`/`Engine` traits.
- `cauce-core` has deliberate cyclic dev-dependencies on `cauce-agent` and `cauce-engines`
  (`crates/cauce-core/Cargo.toml:65-68`), so `cargo test -p cauce-core` compiles the whole
  workspace before running 126 unit tests in 0.49s.
- `mise.toml` already pins `cargo-nextest` 0.9.146 and `sccache` is installed on this machine,
  but `sccache` is not wired into `RUSTC_WRAPPER`. `.cargo/config.toml` is gitignored and
  points `target-dir` at `/Volumes/KeVagiBe/cauce/rust-target`, which fails with
  `Permission denied (os error 13)` when the external SSD is unmounted.
- Git churn since 2026-09-21 is concentrated in `cauce-server` (1,424 file touches) and
  `cauce-core` (373 file touches). Splitting `cauce-core` reduces downstream invalidation;
  splitting `cauce-server` is secondary.

### 2. Where the extensibility gaps are

- **Already cross-language and runtime**: the exec engine protocol v2 (JSONL over stdio,
  `sdk/python/cauce_engine_sdk`), declarative YAML engine specs
  (`$CAUCE_CONFIG_DIR/engines/*.yaml`), `[[engines]]` TOML entries, `PUT /api/config` hot
  reload, and `report::register_section` / `report::register_sink` (the only process-global
  plugin registry in the tree).
- **Compile-time only**: `Store` (37 async methods, `crates/cauce-core/src/store/mod.rs:942`),
  `Engine` (`crates/cauce-core/src/engine.rs:149`), `ChatProvider`
  (`crates/cauce-core/src/ai/mod.rs:82`), `ToolExecutor`
  (`crates/cauce-agent/src/tools.rs:49`), and `AgentObserver`
  (`crates/cauce-agent/src/observer.rs:137`) are all `Arc<dyn Trait>` with no runtime
  registration path.
- **Hardcoded enums and tables**: `AiProtocol` (`OpenAi | Anthropic`,
  `crates/cauce-core/src/config/mod.rs:1112`) is matched in `provider_client`
  (`crates/cauce-core/src/ai/mod.rs:56`). `EngineKind` (`Declarative | Exec | Replay`,
  `crates/cauce-core/src/config/mod.rs:1238`) is matched in `factory.rs:69-111`. The axum
  `ROUTES` table (`crates/cauce-server/src/routes.rs:151`), MCP `#[tool_router]` methods
  (`crates/cauce-server/src/mcp/mod.rs:252-718`), and every `discovery.rs` document are
  compile-time.
- **WASM today is a deployment demo, not a plugin loader**:
  `crates/cauce-server/examples/wasm_edge_harness.rs` drives the axum router via
  `tower::ServiceExt::oneshot` with `MemoryStore` and a `MockEdgeEngine`. There is no
  `wasmtime`, no guest ABI, and no plugin manifest anywhere in the workspace.
- **WASM 0.2 target**: `wasm32-wasip2` compilation of `cauce-core` + `cauce-engines` is a
  separate concern (deployment target, `.agents/notes/2026-11-05-astro-and-wasm.md`), not
  the same thing as hosting guest plugins in `cauce serve`.

## Decisions

1. **Stay on Rust for the core.** Do not migrate to `pyscriptc` or `scriptc`. Revisit
   `scriptc` only if a future spike proves SSE streaming, MCP and `node:sqlite` coverage on
   a real slice; revisit `pyscriptc` never for the server (plain CPython + FastAPI would be
   the Python option, at the cost of the single-binary and RSS budgets).
2. **Fix Rust dev speed in place**: split `cauce-core` into leaf crates, break the cyclic
   dev-dependency on `cauce-core` unit tests, wire `sccache` + `cargo-nextest` into the
   local dev loop, and add a measured compile-time budget check.
3. **Extensibility is a versioned plugin boundary, not a language rewrite**:
   - **Out-of-process plugins (default, any language)**: extend the existing exec JSONL
     pattern beyond search engines to **tools** and **AI providers**, versioned with the
     same optimistic negotiation discipline as exec protocol v2. Ship a TypeScript SDK
     (`later/ts-sdk.md`, #69) alongside the Python SDK.
   - **In-process sandboxed plugins (Rust host, WASM guests)**: add `cauce-plugins` hosting
     WASM Component Model guests (`wasmtime`) behind a versioned WIT world, starting with
     **engines** and **tools**, with fuel/epoch deadlines, memory caps, and host-mediated
     HTTP egress through `HttpClient` (never raw sockets).
   - **Config-driven registration for built-in Rust impls**: replace hardcoded enum matches
     with a `Registry` populated at startup (`Store`, `ChatProvider`, `ToolExecutor`,
     `Engine` runtimes), so a second Rust binary or a dynamically loaded plugin can register
     without editing `cauce-core` or `cauce-server`.
   - **Discovery and MCP surfaces reflect the registry**: MCP tools and `/.well-known/*`
     discovery documents advertise registered plugin capabilities instead of only the
     hardcoded built-ins.

## Non-goals

- Rewriting `cauce-server` or the Svelte SPA.
- Loading arbitrary native dynamic libraries (`.so`/`.dylib`) into the host process
  (unsandboxed, ABI-fragile; out-of-process exec covers native code safely).
- Building an OTA plugin marketplace (OTA engine specs remain `later/ota-engine-registry.md`,
  #64; plugin distribution uses local paths + signed bundles later).
- Changing the `Engine` search contract, the golden path on `replay`, or the memory budgets
  (`< 80 MB` full, `< 50 MB` headless, `< 40 MB` mcp idle; `wasmtime` is behind a non-default
  `plugins-wasm` cargo feature until its idle RSS cost is measured).

## Steps

| Step | Title | Effort | Depends on |
|---|---|---|---|
| W10-01 (#344) | Build-time baseline, sccache wiring, and target-dir fallback | S | — |
| W10-02 (#345) | Split `cauce-types` and `cauce-config` out of `cauce-core` | L | W10-01 (#344) |
| W10-03 (#346) | Split `cauce-pipeline` and break the `cauce-core` dev-dep cycle | L | W10-02 (#345) |
| W10-04 (#347) | Runtime `Registry` for Store, ChatProvider, ToolExecutor, EngineKind | M | W10-03 (#346) |
| W10-05 (#348) | Exec protocol v3: tool and AI-provider plugins + TS SDK | L | W10-04 (#347) |
| W10-06 (#349) | `cauce-plugins`: WASM Component Model host (engines + tools) | XL | W10-04 (#347) |
| W10-07 (#350) | Plugin-aware MCP tools, discovery metadata, and docs | M | W10-05, W10-06 |
