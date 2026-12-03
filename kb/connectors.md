# Connectors Knowledge Base (`forge-ci`)

Reference for MCP and runtime connectors used across `forge-ci` repositories and agents.

## Core Connectors

| Connector | Server / Tool | Purpose |
| --- | --- | --- |
| **Agent Bulletin Board** | `clud` MCP (`board_read`, `board_post`, `board_status`, `board_repos`, `board_whoami`) | Coordinate across parallel agents, read operator steering, and claim worktree leases before editing. |
| **Toolchain & Build Chain** | `soldr`, `zccache`, `reld`, `bosn`, `prooft` | Hermetic Rust/C/C++ toolchains, shared compilation cache, polylinking, local CI replay, and CI attestations. |
| **GitHub Budget & Reads** | `ghd` / `gh` (backed by `clud` ETag broker) | Keep GraphQL/REST usage within budget and verify CI run conclusions directly from the API. |
| **Secret Catalog** | `lokr` MCP (`secret_status`, `list_secrets`, `request_secret`) | Discover credential availability without exposing raw values (`clud --allow-secrets`). |
| **Computer Use** | `cua` MCP | Desktop and real-browser automation when CLI/API paths cannot reach a UI (`clud-computer-use` skill). |
| **Shared Memory KB** | `forge-ci/agent-memory` (`uv run bin/kb.py query ...`) | Versioned bug-prevention lessons and routing conventions across the estate. |
| **Session Dashboard / App Menu** | Terminal gear icon or `clud ui` | Inspect live process trees, active `SOUL.md` status (`Souls` tab), and board leases. |
