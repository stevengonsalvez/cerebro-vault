---
login: "roli-lpci"
name: null
discovered_via: "fanout"
discovered_via_all:
  - "fanout"
provenance_repos:
  - "alirezarezvani/claude-skills"
  - "simonw/llm"
admitted: true
low_n: false
repos_populated: true
generated_at: "2026-12-12T07:07:32.433986+00:00"
provenance:
  - "0eec722f11509f67"
  - "3cb7ff1cdcf97c6b"
  - "97c4e9cb8b163ddb"
  - "9d52bf97ae057251"
  - "c7515e0fa4368a55"
  - "d3abe74726b22711"
  - "e7c647c4d0689526"
pushes_per_week: [38, 33, 35, 0, 0, 4, 0, 0, 0, 0, 0, 0, 1]
windows:
  "7d":
    pushes: 1
    distinct_repos: 1
    active_days: 1
    repos_not_owned: 1
    not_owned_basenames: 1
    not_owned_owners: 1
  "30d":
    pushes: 1
    distinct_repos: 1
    active_days: 1
    repos_not_owned: 1
    not_owned_basenames: 1
    not_owned_owners: 1
  "90d":
    pushes: 111
    distinct_repos: 42
    active_days: 20
    repos_not_owned: 31
    not_owned_basenames: 31
    not_owned_owners: 1
automation:
  state: "clear"
  push_per_day: 5.5500
  repo_per_active_day: 2.1000
  not_owned_ratio: 0.7381
  basename_concentration: 0.0476
  shapes: []
  shape_evidence: []
  cleared_by: null
  cleared_on: null
  fork_provenance: null
  prefilter: "rest_verified"
facets:
  "7d":
    pushes: 1
    distinct_repos: 1
    pushes_per_repo: 1.0000
    active_days: 1
    repos_not_owned: 1
    not_owned_basenames: 1
    not_owned_owners: 1
  "30d":
    pushes: 1
    distinct_repos: 1
    pushes_per_repo: 1.0000
    active_days: 1
    repos_not_owned: 1
    not_owned_basenames: 1
    not_owned_owners: 1
  "90d":
    pushes: 111
    distinct_repos: 42
    pushes_per_repo: 2.6429
    active_days: 20
    repos_not_owned: 31
    not_owned_basenames: 31
    not_owned_owners: 1
reasons:
  - "provenance: 7 vault signal(s) — pass"
  - "activity: 20 active days in 90d — pass"
  - "automation: clear — pass"
repos:
  - name: "claude-router"
    title: "claude-router"
    description: "claude-router is a local prompt router that picks the right Claude model tier and prepends the right scaffold using local embeddings before you call the API. A deterministic routing layer for eval, research, content, and review prompts that helps teams stop overspending on Sonnet and Opus when Haiku plus structure is enough."
    language: "Python"
    topics:
      - "ai-reliability"
      - "anthropic"
      - "claude"
      - "cost-optimization"
      - "developer-tools"
      - "embeddings"
      - "hermes-labs"
      - "llm"
      - "llm-cost"
      - "llm-ops"
      - "llm-routing"
      - "local-embeddings"
      - "local-first"
      - "model-routing"
      - "ollama"
      - "prompt-engineering"
      - "prompt-routing"
      - "python"
    stars_fact: 3
    first_seen: null
    last_push: "2026-12-08"
  - name: "quick-gate-python"
    title: "quick-gate-python"
    description: "quick-gate-python (PyPI: pygate-ci) is a deterministic Python CI quality gate that normalizes Ruff, Pyright, and pytest results into one fail-fast decision, attempts bounded auto-repair, and escalates with machine-readable evidence for humans or agents when it cannot finish safely. A gate-and-escalate wrapper, not a lint dashboard."
    language: "Python"
    topics:
      - "agent-skills"
      - "ai-agents"
      - "ai-reliability"
      - "auto-repair"
      - "ci"
      - "ci-cd"
      - "claude-code-plugin"
      - "cli"
      - "code-quality"
      - "gemini-cli-extension"
      - "github-actions"
      - "hermes-labs"
      - "linting"
      - "llmops"
      - "pre-commit"
      - "pypi"
      - "pyright"
      - "pytest"
      - "python"
      - "quality-gate"
    stars_fact: 1
    first_seen: null
    last_push: "2026-12-08"
  - name: "roli-lpci"
    title: "roli-lpci"
    description: "Roli Bosch, founder of Hermes Labs. Philosophy of language applied to how AI systems are instructed and evaluated. Research, open-source tools, upstream fixes."
    language: null
    topics: []
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-08"
  - name: "agent-trash-guard"
    title: "agent-trash-guard"
    description: "Recoverable deletion guard and trash workflow for Claude Code, Codex, and Gemini CLI agents"
    language: "Python"
    topics:
      - "agent-skills"
      - "ai-agents"
      - "claude-code"
      - "claude-code-plugin"
      - "cli"
      - "codex"
      - "developer-tools"
      - "file-recovery"
      - "gemini-cli-extension"
      - "git"
      - "hermes-labs"
      - "safety"
      - "undo"
    stars_fact: 2
    first_seen: null
    last_push: "2026-10-08"
  - name: "hermes-gate"
    title: "hermes-gate"
    description: "Receipt-bound completion rail for coding agents"
    language: "Python"
    topics:
      - "agent-skills"
      - "ai-agents"
      - "ci-cd"
      - "claude-code"
      - "claude-code-plugin"
      - "code-quality"
      - "coding-agents"
      - "continuous-integration"
      - "developer-tools"
      - "github-actions"
      - "hermes-labs"
      - "python"
      - "quality-gate"
      - "reproducibility"
    stars_fact: 3
    first_seen: null
    last_push: "2026-11-26"
  - name: "csv-quality-gate"
    title: "csv-quality-gate"
    description: "csv-quality-gate is a command-line data quality gate that runs CSV preflight validation, failing fast before an ML or LLM pipeline ingests broken, incomplete, duplicated, or junk input. It checks missing columns, empty files, empty cells, and duplicate rows, returning pass, warn, or fail with matching exit codes. Stdlib-only, CI-ready."
    language: "Python"
    topics:
      - "agent-skills"
      - "ai-reliability"
      - "ci"
      - "claude-code-plugin"
      - "cli"
      - "csv"
      - "data-quality"
      - "data-validation"
      - "developer-tools"
      - "etl"
      - "gemini-cli-extension"
      - "github-actions"
      - "hermes-labs"
      - "llm-ops"
      - "ml-pipeline"
      - "pipeline"
      - "pre-commit"
      - "preflight"
      - "python"
      - "quality-gate"
    stars_fact: 1
    first_seen: null
    last_push: "2026-09-29"
---

# roli-lpci

111 pushes across 42 repositories on 20 active days in the last 90 days of public GitHub push activity.

https://github.com/roli-lpci
