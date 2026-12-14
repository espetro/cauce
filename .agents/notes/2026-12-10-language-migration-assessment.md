# Language migration assessment: Rust -> Python (pyscriptc) or TypeScript (scriptc)

Date: 2026-12-10. Research only; no code changed.

## Question

Assess tradeoffs of migrating cauce v3 (Rust, ~44k LoC across 6 crates) to Python via
`../pyscriptc` (sigilco/pyscriptc @ 300c262d, v0.10.0) or TypeScript via `../scriptc`
(vercel-labs/scriptc fork @ f9344d5f69, upstream v0.5.1), given (a) Rust dev-speed pain and
(b) the need to keep cauce extensible by other tools/services via extensions/plugins.

## Measured Rust dev-speed baseline (this machine, 2026-12-10)

- Cold `cargo check --workspace --all-targets` (scratch target dir): **4m 56s**.
- One-line `touch crates/cauce-core/src/lib.rs` -> `cargo check -p cauce-server --all-targets`:
  **53.6s**.
- `cargo test -p cauce-core --lib` (compile + 126 tests): **1m 55s**, of which the tests
  themselves run in **0.49s**.
- Root cause of slow inner loop: `cauce-core` is a large crate (~15k+ LoC) that everything
  depends on; `async_trait` + `dyn` + `ts-rs`/`schemars`/`serde` derives amplify downstream
  re-checks; linking debug binaries dominates test turnaround.
- Mitigations that do NOT require a rewrite: split `cauce-core` into smaller leaf crates
  (`cauce-types`, `cauce-config`, `cauce-pipeline`), use `cargo check` + `cargo-nextest` +
  `mold`/`lld` linker, keep `cargo test -p <crate>` scoped, and use `sccache`/shared target
  dir (note: `.cargo/config.toml` points `target-dir` at `/Volumes/KeVagiBe/cauce/rust-target`,
  which was unmounted in this session).

## Extensibility seams in cauce today

- **Cross-language / runtime**: exec protocol v2 (JSONL over stdio, `sdk/python/cauce_engine_sdk`),
  declarative YAML engine specs (`$CAUCE_CONFIG_DIR/engines/*.yaml`), `[[engines]]` TOML config,
  `PUT /api/config` hot reload, `report::register_section`/`register_sink` (only process-global
  plugin registry). WASM today is a deployment demo (`wasm_edge_harness.rs`), NOT a plugin loader.
- **Rust-only (compile-time)**: `Store` (37 async methods), `Engine`, `ChatProvider`,
  `ToolExecutor`, `AgentObserver` are `Arc<dyn Trait>` but have no runtime registration path.
  `AiProtocol` (`OpenAi | Anthropic`), `EngineKind` (`Declarative | Exec | Replay`), the axum
  `ROUTES` table, MCP `#[tool_router]` tools, and `discovery.rs` documents are all hardcoded.
- **Implication**: extensibility is a *missing plugin ABI/registry* problem, not a language
  problem. Rewriting in Python or TS without designing a plugin boundary reproduces the same
  closed system in a slower-to-compile or less-typed language.

## pyscriptc (v0.10.0, Alpha) verdict: NOT viable for cauce's server

- Subset explicitly refuses cauce's core shapes: decorator-routed HTTP frameworks
  (FastAPI/Flask), dynamic registries / `getattr` dispatch (MCP tool routers, plugin registries),
  loosely-typed message dicts (LLM agent loop). See `docs/guide/python-subset.md:50-55`.
- Stdlib: 1 full, 71 partial; 1,139 pass vs 10,314 fence probes. `ssl` and `http.client` do not
  compile (`PS2001`). `http.server` is loopback-only, single-threaded, one request per dispatch.
  `asyncio` streams are blocking underneath (`drain()` parks the whole loop).
- PyPI: 21-package corpus = 2 full, 11 partial, 8 none; real-script corpus = 3/39 compile.
- Island (`--fallback=cpython`) demotes whole modules transitively (measured 41% pass -> 100%
  island on a Flask+LLM backend), has cross-boundary marshalling cost, and is slower to start
  than plain CPython on real apps.
- No incremental compile (all-or-nothing content-hash cache); yt-dlp (1,043 files) = 2m 20s.
- Useful only for: typed pure-Python hot kernels or small CLI utilities, or plain CPython
  (FastAPI/uvicorn) if Python is chosen without the native-binary constraint.

## scriptc (v0.5.1, experimental) verdict: plausible for a TS server, NOT a drop-in

- Node 24 API ledger: 2,074 supported / 757 partial / 444 not-implemented / 396 by-design.
  Strong: `node:sqlite` (50/59 supported, vendored amalgamation), `crypto` (142/179),
  `zlib` (77/115), `net` (98/122), native epoll/kqueue loop, vendored mbedTLS, ~1ms startup,
  partition-level incremental compilation, dual-run testing under Node + compiled binary.
- Weak/blocking for cauce: `stream` mostly partial (24 supported / 115 partial), `http2`
  50 not-implemented, `worker_threads` 5 supported / 45 partial, `eval`/`new Function` throw,
  `node:vm` refused, Node-API `.node` addons refused, no runtime `dlopen`/`dlsym` (FFI is
  build-time manifest only), no V8 line coverage for compiled code.
- npm ecosystem: packages with unsupported constructs compile to a runtime throw; Drizzle and
  rxjs do not compile upstream yet (fork PRs #4944/#4956 pending maintainer CI approval).
- Fork (`espetro/scriptc`) adds libnode packaging/release engineering (16 commits ahead) and
  16 open upstream PRs blocked on maintainer CI; it does not add new language capability.
- MCP: official TypeScript SDK uses dynamic schema/reflection patterns that would need a
  `scriptc coverage` spike to verify.

## Recommendation

1. Do NOT migrate to pyscriptc. If Python is desired, use plain CPython + FastAPI + uvicorn
   (accepting loss of the single-static-binary / <50MB RSS goals) and keep Rust for any hot path.
2. Do NOT rewrite the whole core in scriptc now. If TS is attractive, spike a thin slice
   (SQLite `Store` + `/api/search` + SSE + MCP) and run `scriptc coverage` + dual-run tests.
3. Fix Rust dev speed in place (crate splitting, linker/nextest, shared target dir) AND build
   the actual extensibility layer in Rust: a versioned plugin ABI (WASM Component Model via
   `wasmtime` for sandboxed in-process plugins + the existing exec JSONL protocol for
   out-of-process tools in any language), plus config-driven registration for `Store`,
   `ChatProvider`, `ToolExecutor`, MCP tools, and discovery docs.
