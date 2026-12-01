# Quickstart

Local metasearch for humans and agents: one self-contained Rust binary that serves a web UI, an HTTP API, and an MCP server over a shared TTL cache.

These docs cover **using, configuring, and deploying** cauce.
If you run a `cauce serve` process: locally or as a public instance: this is the place.
Developer-facing internals (builds, UI specs, architecture) live under **Developers Guide** (mirrored from `.agents/docs/` in the repo).

## Where to start

- **[Install](install/)**: release binary or `cargo install`, then `cauce serve`.
- **[HTTP API](api/)**: the JSON surface: search, answers, cache, engines, and the error codes.
- **[Agents](agents/)**: point Claude Code, Hermes, or any MCP client at `/mcp`.
- **[Deploy](deploy/)**: VPS, Cloudflare Pages + tunnel, Docker, Lambda, WASM / Serverless, and sizing.
- **[Threads](threads/)**: saved follow-up conversations and the `/api/threads` endpoints.
- **[Reporting](reporting/)**: generate a self-contained diagnostics bundle.

## For agents

This site ships machine-readable endpoints alongside the pages: [`/llms.txt`](/llms.txt) indexes every doc as markdown links for LLM context, and [`/llms-full.txt`](/llms-full.txt) is the whole site as one flat text file.

## Getting help

Bugs and ideas: <https://github.com/espetro/cauce/issues>.
The `--help` output of each subcommand is the ground truth for flags.
