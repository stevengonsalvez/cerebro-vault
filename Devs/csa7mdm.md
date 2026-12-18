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
generated_at: "2026-12-18T07:05:25.023064+00:00"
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
  - name: "subagent-gate"
    title: "subagent-gate"
    description: "Zero-dependency PreToolUse policy gate for Claude Code subagent spawns"
    language: "JavaScript"
    topics:
      - "ai-agents"
      - "claude-code"
      - "developer-tools"
      - "hooks"
      - "llm-cost-control"
      - "nodejs"
      - "policy-gate"
      - "pretooluse"
      - "subagent"
      - "zero-dependency"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-11"
  - name: "mizan"
    title: "mizan"
    description: "Local-first multi-agent control plane & 4-tool stdio SQLite FTS5 MCP hub for Claude Code, Codex, Cursor, OpenCode & Antigravity. Zero deps, hardened localhost security, 0-token Kaizen audits."
    language: "JavaScript"
    topics:
      - "agent-control-plane"
      - "ai-agents"
      - "ai-coding-agents"
      - "claude-code"
      - "codex"
      - "codex-cli"
      - "control-plane"
      - "cursor"
      - "cursor-rules"
      - "developer-productivity"
      - "developer-tools"
      - "indie-hacker"
      - "local-first"
      - "mcp"
      - "mcp-server"
      - "multi-agent"
      - "multi-agent-orchestration"
      - "nodejs"
      - "opencode"
      - "sqlite-fts5"
    stars_fact: 3
    first_seen: null
    last_push: "2026-12-13"
  - name: "a2a-gateway"
    title: "a2a-gateway"
    description: "Lean, production-grade Rust A2A Edge Gateway with strict JSON/CSRF defense, SSE streaming proxy, Mizan zero-PII telemetry, and MCP 2.0 discovery."
    language: "Rust"
    topics:
      - "a2a"
      - "agent-to-agent"
      - "ai-agents"
      - "axum"
      - "claude-code"
      - "crates"
      - "developer-tools"
      - "edge-gateway"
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
    stars_fact: 17
    first_seen: "2026-12-06T07:00:55.088858+00:00"
    last_push: "2026-12-10"
  - name: "mizan-android-bridge"
    title: "mizan-android-bridge"
    description: "Optional 100% FOSS Android companion APK for Mizan (LAN/Tailscale SSE approvals, Keystore, offline TOTP)"
    language: "Kotlin"
    topics: []
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-13"
  - name: "rust-dev-mcp"
    title: "rust-dev-mcp"
    description: "Zero-unsafe, zero-dependency Pure-Rust MCP server (331.5 KB) for AI-agent borrow-checker diagnostics and anti-clone/unwrap/unsafe hygiene gates."
    language: "Rust"
    topics:
      - "ai-agents"
      - "borrow-checker"
      - "cli"
      - "developer-tools"
      - "maqam-dev-mcp"
      - "mcp"
      - "model-context-protocol"
      - "rust"
      - "static-analysis"
      - "zero-dependencies"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-09"
  - name: "DotNetDevMCP"
    title: "DotNetDevMCP"
    description: "The Roslyn Compiler MCP for .NET AI Agents — 32 compiler-backed tools: exact symbol graph, safe refactoring, dotnet_test_affected & DAG build/test (1,564 NuGet DLs)."
    language: "C#"
    topics:
      - "ai-agents"
      - "ai-coding-agents"
      - "ai-tools"
      - "claude-code"
      - "codex"
      - "csharp"
      - "cursor"
      - "developer-tools"
      - "dotnet"
      - "dotnet-tool"
      - "dotnet10"
      - "mcp"
      - "mcp-server"
      - "model-context-protocol"
      - "nuget"
      - "refactoring"
      - "roslyn"
      - "static-analysis"
    stars_fact: 1
    first_seen: null
    last_push: "2026-12-08"
---

# csa7mdm

6 pushes across 4 repositories on 4 active days in the last 90 days of public GitHub push activity.

https://github.com/csa7mdm
