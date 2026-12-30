---
login: "sx4im"
name: null
discovered_via: "fanout"
discovered_via_all:
  - "fanout"
provenance_repos:
  - "affaan-m/ECC"
admitted: true
low_n: false
repos_populated: true
generated_at: "2026-12-30T07:12:48.375297+00:00"
provenance:
  - "1df6ea1f1256059e"
  - "edb3a626875732de"
pushes_per_week: [18, 39, 34, 18, 30, 50, 43, 52, 56, 61, 33, 290, 210]
windows:
  "7d":
    pushes: 240
    distinct_repos: 58
    active_days: 7
    repos_not_owned: 29
    not_owned_basenames: 10
    not_owned_owners: 20
  "30d":
    pushes: 636
    distinct_repos: 116
    active_days: 30
    repos_not_owned: 35
    not_owned_basenames: 12
    not_owned_owners: 26
  "90d":
    pushes: 934
    distinct_repos: 134
    active_days: 86
    repos_not_owned: 35
    not_owned_basenames: 12
    not_owned_owners: 26
automation:
  state: "clear"
  push_per_day: 10.8605
  repo_per_active_day: 1.5581
  not_owned_ratio: 0.2612
  basename_concentration: 0.1791
  shapes: []
  shape_evidence: []
  cleared_by: null
  cleared_on: null
  fork_provenance: null
  prefilter: "rest_verified"
facets:
  "7d":
    pushes: 240
    distinct_repos: 58
    pushes_per_repo: 4.1379
    active_days: 7
    repos_not_owned: 29
    not_owned_basenames: 10
    not_owned_owners: 20
  "30d":
    pushes: 636
    distinct_repos: 116
    pushes_per_repo: 5.4828
    active_days: 30
    repos_not_owned: 35
    not_owned_basenames: 12
    not_owned_owners: 26
  "90d":
    pushes: 934
    distinct_repos: 134
    pushes_per_repo: 6.9701
    active_days: 86
    repos_not_owned: 35
    not_owned_basenames: 12
    not_owned_owners: 26
reasons:
  - "provenance: 2 vault signal(s) — pass"
  - "activity: 86 active days in 90d — pass"
  - "automation: clear — pass"
repos:
  - name: "skillcheck"
    title: "skillcheck"
    description: "Blind A/B testing for AI agent skills. Benchmark SKILL.md, AGENTS.md, CLAUDE.md and Cursor rules. Compare pass rates with 95% confidence intervals and rerun the eval in CI."
    language: "TypeScript"
    topics:
      - "ab-testing"
      - "agent-evaluation"
      - "agent-skills"
      - "agents-md"
      - "ai-agents"
      - "benchmark"
      - "claude-code"
      - "claude-code-skills"
      - "cli"
      - "copilot-instructions"
      - "cursor-rules"
      - "evals"
      - "llm-eval"
      - "llm-evaluation"
      - "prompt-engineering"
      - "prompt-evaluation"
      - "prompt-testing"
      - "skill-md"
      - "system-prompts"
      - "typescript"
    stars_fact: 40
    first_seen: null
    last_push: "2026-12-22"
  - name: "resultseal"
    title: "resultseal"
    description: "Python validation for AI agent and MCP tool results. Check response freshness, target identity and required fields before agents use tool outputs. Offline CLI and CI replay."
    language: "Python"
    topics:
      - "ai-agents"
      - "autogen"
      - "autogen-sample"
      - "claude-code"
      - "claude-code-plugin"
      - "codex"
      - "contract-testing"
      - "crewai"
      - "guardrails"
      - "hallucination"
      - "langchain"
      - "langgraph"
      - "llamaindex"
      - "mcp"
      - "mcp-hooks"
      - "model-context-protocol"
      - "pydantic-ai"
      - "smolagents"
      - "tool-calling"
      - "tool-validation"
    stars_fact: 9
    first_seen: null
    last_push: "2026-12-23"
  - name: "replaylens"
    title: "replaylens"
    description: "Local session viewer for Claude Code, OpenAI Codex CLI and OpenCode exports. Replay JSONL tool calls, inspect file diffs, find token waste and export offline HTML."
    language: "TypeScript"
    topics:
      - "agent-skills"
      - "anthropic"
      - "claude-code"
      - "claude-code-plugin"
      - "cli"
      - "codex"
      - "codex-cli"
      - "cost-tracking"
      - "devtools"
      - "diff-viewer"
      - "jsonl"
      - "llm-observability"
      - "local-first"
      - "openai"
      - "opencode"
      - "session-replay"
      - "session-viewer"
      - "token-usage"
      - "token-waste"
      - "typescript"
    stars_fact: 7
    first_seen: null
    last_push: "2026-12-24"
  - name: "sx4im"
    title: "sx4im"
    description: null
    language: "JavaScript"
    topics: []
    stars_fact: 3
    first_seen: null
    last_push: "2026-12-26"
  - name: "programming-books-pdf"
    title: "programming-books-pdf"
    description: "Curated programming books for 32 languages, beginner to advanced. Searchable library for Python, JavaScript, Rust, Go, and more."
    language: "TypeScript"
    topics:
      - "awesome-list"
      - "books"
      - "coding-books"
      - "cpp"
      - "ebooks"
      - "education"
      - "free"
      - "golang"
      - "hacktoberfest"
      - "java"
      - "javascript"
      - "kotlin"
      - "learning-resource"
      - "learning-resources"
      - "list"
      - "programming-books"
      - "python"
      - "resource"
      - "rust"
      - "swift"
    stars_fact: 107
    first_seen: null
    last_push: "2026-12-19"
  - name: "chronos"
    title: "chronos"
    description: "Deterministic simulation testing for TypeScript and Node.js. Replay race conditions and network faults by seed in Vitest. Includes a trace viewer and local MCP server."
    language: "TypeScript"
    topics:
      - "agent-skills"
      - "chaos-engineering"
      - "concurrency"
      - "crdt"
      - "deterministic-simulation-testing"
      - "deterministic-testing"
      - "discrete-event-simulation"
      - "distributed-systems"
      - "fault-injection"
      - "javascript"
      - "mcp-server"
      - "network-simulation"
      - "nodejs"
      - "race-conditions"
      - "reproducibility"
      - "simulation-testing"
      - "testing-framework"
      - "trace-viewer"
      - "typescript"
      - "vitest"
    stars_fact: 18
    first_seen: null
    last_push: "2026-12-22"
---

# sx4im

934 pushes across 134 repositories on 86 active days in the last 90 days of public GitHub push activity.

https://github.com/sx4im
