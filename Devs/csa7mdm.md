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
generated_at: "2026-12-28T07:14:08.301901+00:00"
provenance:
  - "6d723d617fd4ba14"
pushes_per_week: [0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0]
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
    pushes: 3
    distinct_repos: 2
    active_days: 2
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
automation:
  state: "clear"
  push_per_day: 1.5000
  repo_per_active_day: 1.0000
  not_owned_ratio: 0.0000
  basename_concentration: 0.5000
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
    pushes: 3
    distinct_repos: 2
    pushes_per_repo: 1.5000
    active_days: 2
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
reasons:
  - "provenance: 1 vault signal(s) — pass"
  - "activity: 2 active days in 90d — below the 5-day line, LABELLED low-n (never suppressed)"
  - "automation: clear — pass"
repos:
  - name: "dotnet10-production-observability-starter"
    title: "dotnet10-production-observability-starter"
    description: ".NET 10 production observability starter: OpenTelemetry logs/metrics/traces, PII log redaction, K8s health probes, RFC 7807 ProblemDetails, Serilog, and Jaeger Docker stack."
    language: "C#"
    topics:
      - "aspnetcore"
      - "dotnet"
      - "dotnet10"
      - "mizan"
      - "observability"
      - "opentelemetry"
      - "serilog"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-27"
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
    last_push: "2026-12-27"
  - name: "mizan-dag"
    title: "mizan-dag"
    description: "Schedules parallel coding agents so no two edit the same file, and tells you when one agent is the better choice. Pure Rust, zero dependencies."
    language: "Rust"
    topics:
      - "agent-orchestration"
      - "ai-agents"
      - "claude-code"
      - "cli"
      - "codex"
      - "coding-agents"
      - "dag"
      - "developer-tools"
      - "forbid-unsafe"
      - "mcp"
      - "mizan"
      - "multi-agent"
      - "parallel-execution"
      - "rust"
      - "scheduler"
      - "zero-dependencies"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-27"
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
    last_push: "2026-12-27"
  - name: "AutoMender"
    title: "AutoMender"
    description: "Autonomous AI Agent that detects, analyzes, and self-heals .NET runtime errors using Semantic Kernel & Roslyn."
    language: "C#"
    topics:
      - "ai-agent"
      - "automation"
      - "csharp"
      - "deepseek"
      - "docker"
      - "dotnet"
      - "dotnet10"
      - "groq"
      - "microservices"
      - "observability"
      - "openai"
      - "rabbitmq"
      - "roslyn"
      - "self-healing"
      - "semantic-kernel"
      - "static-analysis"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-26"
  - name: "performance-poc"
    title: "performance-poc"
    description: "Performance comparison between PostgreSQL and RabbitMQ for queuing workloads"
    language: "C#"
    topics:
      - "benchmark"
      - "benchmarkdotnet"
      - "csharp"
      - "distributed-systems"
      - "docker-compose"
      - "dotnet"
      - "latency"
      - "message-broker"
      - "microservices"
      - "performance"
      - "postgresql"
      - "producer-consumer"
      - "queuing"
      - "rabbitmq"
      - "throughput"
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-26"
---

# csa7mdm

3 pushes across 2 repositories on 2 active days in the last 90 days of public GitHub push activity.

https://github.com/csa7mdm
