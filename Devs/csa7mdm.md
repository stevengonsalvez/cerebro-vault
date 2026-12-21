---
login: "csa7mdm"
name: null
discovered_via: "vault"
discovered_via_all:
  - "vault"
provenance_repos:
  - "csa7mdm/a2a-gateway"
admitted: true
low_n: true
repos_populated: true
generated_at: "2026-12-21T07:05:19.149898+00:00"
provenance:
  - "6d723d617fd4ba14"
pushes_per_week: [3, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0]
windows:
  "7d":
    pushes: 0
    distinct_repos: 0
    active_days: 0
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "30d":
    pushes: 1
    distinct_repos: 1
    active_days: 1
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "90d":
    pushes: 6
    distinct_repos: 4
    active_days: 4
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
automation:
  state: "clear"
  push_per_day: 1.5000
  repo_per_active_day: 1.0000
  not_owned_ratio: 0.0000
  basename_concentration: 0.2500
  shapes: []
  shape_evidence: []
  cleared_by: null
  cleared_on: null
  fork_provenance: null
  prefilter: "rest_verified"
facets:
  "7d":
    pushes: 0
    distinct_repos: 0
    pushes_per_repo: 0.0000
    active_days: 0
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "30d":
    pushes: 1
    distinct_repos: 1
    pushes_per_repo: 1.0000
    active_days: 1
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "90d":
    pushes: 6
    distinct_repos: 4
    pushes_per_repo: 1.5000
    active_days: 4
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
reasons:
  - "provenance: 1 vault signal(s) — pass"
  - "activity: 4 active days in 90d — below the 5-day line, LABELLED low-n (never suppressed)"
  - "automation: clear — pass"
repos:
  - name: "a2a-gateway"
    title: "a2a-gateway"
    description: "Lean, production-grade Rust A2A Edge Gateway with strict JSON/CSRF defense, SSE streaming proxy, Mizan zero-PII telemetry, and MCP 2.0 discovery."
    language: "Rust"
    topics:
      - "a2a"
      - "agent-to-agent"
      - "ai-agents"
      - "ai-infrastructure"
      - "axum"
      - "claude-code"
      - "crates"
      - "developer-tools"
      - "edge-gateway"
      - "json-rpc"
      - "llm-infrastructure"
      - "mcp"
      - "mcp-server"
      - "model-context-protocol"
      - "multi-agent"
      - "oauth2"
      - "reverse-proxy"
      - "rust"
      - "rust-lang"
      - "security"
    stars_fact: 18
    first_seen: "2026-12-06T07:00:55.088858+00:00"
    last_push: "2026-12-20"
  - name: "csa7mdm"
    title: "csa7mdm"
    description: "Ahmed Mustafa — Building the Maqam Local-First AI, Rust & .NET Engineering Suite (Mizan, A2A Gateway, DotNetDevMCP, LangExtract Core, Maqam Proof & Pulse)."
    language: null
    topics:
      - "a2a"
      - "ai-agents"
      - "cairo"
      - "claude-code"
      - "developer-tools"
      - "dotnet"
      - "egypt"
      - "llm-infrastructure"
      - "local-first"
      - "maqam"
      - "mcp"
      - "mcp-server"
      - "multi-agent"
      - "open-source"
      - "roslyn"
      - "rust"
      - "security"
      - "sqlite"
      - "systems-engineering"
      - "wasm"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-21"
  - name: "subagent-gate"
    title: "subagent-gate"
    description: "Zero-dependency PreToolUse policy gate for Claude Code subagent spawns"
    language: "JavaScript"
    topics:
      - "agent-orchestration"
      - "ai-agents"
      - "ai-safety"
      - "automation"
      - "claude-code"
      - "codex"
      - "cursor"
      - "developer-tools"
      - "governance"
      - "guardrails"
      - "llm-ops"
      - "local-first"
      - "maqam"
      - "mcp"
      - "multi-agent"
      - "nodejs"
      - "open-source"
      - "policy-engine"
      - "security"
      - "workflow"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-16"
  - name: "rust-dev-mcp"
    title: "rust-dev-mcp"
    description: "Zero-unsafe, zero-dependency Pure-Rust MCP server (331.5 KB) for AI-agent borrow-checker diagnostics and anti-clone/unwrap/unsafe hygiene gates."
    language: "Rust"
    topics:
      - "ai-agents"
      - "ai-coding-agents"
      - "borrow-checker"
      - "cargo"
      - "claude-code"
      - "cli"
      - "clippy"
      - "code-intelligence"
      - "codex"
      - "cursor"
      - "developer-tools"
      - "llm-tools"
      - "local-first"
      - "maqam-dev-mcp"
      - "mcp"
      - "model-context-protocol"
      - "rust"
      - "rust-analyzer"
      - "static-analysis"
      - "zero-dependencies"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-15"
  - name: "maqam-proof"
    title: "maqam-proof"
    description: "Zero-knowledge Rust+WASM Proof-of-Creation, RFC 3161 TSA, OpenTimestamps Merkle & Click-Wrap Mutual NDA engine (23,697 RPS, 93.6 KB WASM, 11.88 MB RAM)"
    language: "Rust"
    topics:
      - "ai-safety"
      - "audit-log"
      - "blake3"
      - "c2pa"
      - "content-credentials"
      - "cryptography"
      - "digital-signature"
      - "offline-first"
      - "open-source"
      - "opentimestamps"
      - "provenance"
      - "rfc3161"
      - "rust"
      - "sqlite"
      - "tamper-evident"
      - "timestamping"
      - "verifiable-logs"
      - "wasm"
      - "webassembly"
      - "zero-knowledge"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-14"
  - name: "maqam-pulse"
    title: "maqam-pulse"
    description: "Maqam Pulse (ونيس) — 801 KB Pure-Rust, Zero-Crate Windows 11 Calm System Monitor, WASAPI Winamp Spectrum & Atomic Self-Updater."
    language: "Rust"
    topics:
      - "ai-agents"
      - "claude-code"
      - "cloudflare-workers"
      - "desktop-widget"
      - "developer-tools"
      - "lightweight"
      - "mcp"
      - "mcp-server"
      - "oauth2"
      - "observability"
      - "open-source"
      - "productivity"
      - "rust"
      - "system-monitor"
      - "telemetry"
      - "wasapi"
      - "win32"
      - "windows"
      - "windows-11"
      - "zero-dependencies"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-20"
---

# csa7mdm

6 pushes across 4 repositories on 4 active days in the last 90 days of public GitHub push activity.

https://github.com/csa7mdm
