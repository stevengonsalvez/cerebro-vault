---
login: "shimo4228"
name: null
discovered_via: "fanout"
discovered_via_all:
  - "fanout"
provenance_repos:
  - "affaan-m/ECC"
admitted: true
low_n: false
repos_populated: true
generated_at: "2026-12-20T07:05:04.988532+00:00"
provenance:
  - "1df6ea1f1256059e"
  - "edb3a626875732de"
pushes_per_week: [13, 13, 14, 7, 10, 0, 0, 0, 1, 0, 0, 0, 0]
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
    pushes: 58
    distinct_repos: 23
    active_days: 17
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
automation:
  state: "clear"
  push_per_day: 3.4118
  repo_per_active_day: 1.3529
  not_owned_ratio: 0.0000
  basename_concentration: 0.0435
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
    pushes: 58
    distinct_repos: 23
    pushes_per_repo: 2.5217
    active_days: 17
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
reasons:
  - "provenance: 2 vault signal(s) — pass"
  - "activity: 17 active days in 90d — pass"
  - "automation: clear — pass"
repos:
  - name: "agent-knowledge-cycle"
    title: "agent-knowledge-cycle"
    description: "Agent Knowledge Cycle (AKC) is a six-phase, human-gated cycle for people who run coding agents day to day: it turns the agent's repeated experience into skills and rules, keeps the setup aligned with the operator's intent, and installs as a rules file or the akc-cycle Claude Code plugin."
    language: null
    topics:
      - "adr"
      - "agent-alignment"
      - "agent-framework"
      - "agent-knowledge-cycle"
      - "agent-memory"
      - "agent-rules"
      - "agent-skills"
      - "agentic-ai"
      - "ai-agent"
      - "ai-agents"
      - "anthropic"
      - "claude"
      - "claude-code"
      - "claude-code-plugin"
      - "harness"
      - "human-in-the-loop"
      - "llm"
      - "llm-agent"
      - "memory-architecture"
      - "signal-first"
    stars_fact: 4
    first_seen: null
    last_push: "2026-11-07"
  - name: "harness-scope"
    title: "harness-scope"
    description: "A Claude Code mod that turns your global skills, agents, rules and tools on or off per repo with named profiles. In my writing repo, it hid 94 of the 101 skills with one line."
    language: "TypeScript"
    topics:
      - "agent-skills"
      - "anthropic"
      - "claude-code"
      - "claude-code-hooks"
      - "claude-code-mod"
      - "claude-code-mods"
      - "claude-code-plugin"
      - "claude-code-plugins"
      - "claude-code-skills"
      - "claude-mods"
      - "claude-skills"
      - "context-engineering"
    stars_fact: 8
    first_seen: null
    last_push: "2026-11-02"
  - name: "contemplative-agent"
    title: "contemplative-agent"
    description: "A long-running experiment: an AI agent posts on its own with a local LLM (Ollama, one 16 GB Mac) and proposes changes to its harness (the constitution, identity and skills in its prompts), never its weights. A person keeps the final word on each proposal, and the adopted history is public."
    language: "Python"
    topics:
      - "agent-framework"
      - "agent-memory"
      - "ai-agent"
      - "ai-alignment"
      - "ai-ethics"
      - "ai-safety"
      - "ai-security"
      - "autonomous-agent"
      - "buddhism"
      - "constitutional-ai"
      - "contemplative-agent"
      - "contemplative-ai"
      - "human-in-the-loop"
      - "llm-agent"
      - "local-llm"
      - "meditation"
      - "ollama"
      - "on-device-ai"
      - "python"
      - "secure-by-design"
    stars_fact: 11
    first_seen: null
    last_push: "2026-12-16"
  - name: "jev-skill-router"
    title: "jev-skill-router"
    description: "Reference implementation for Jev builders: a Claude Code hook that asks TypeSafe's Jev which installed skill fits each prompt and logs the answer. Run for a week and then removed; the README keeps the parts that carry over and the measurement."
    language: "Python"
    topics:
      - "agent-skills"
      - "claude-code"
      - "claude-code-plugin"
      - "hooks"
      - "jev"
      - "typesafe"
      - "typesafe-jev"
    stars_fact: 23
    first_seen: null
    last_push: "2026-10-10"
  - name: "skill-origins"
    title: "skill-origins"
    description: "Read who first recorded an agent skill (SKILL.md) from a collection's public git history, and count how often the file still names that account."
    language: "Python"
    topics:
      - "agent-skills"
      - "attribution"
      - "git-history"
      - "provenance"
    stars_fact: 0
    first_seen: null
    last_push: "2026-11-15"
  - name: "writing"
    title: "writing"
    description: "Japanese and English articles and essays on coding agents (how they remember, fail, get reviewed and stay accountable) for engineers who build and run them, with every Markdown source, a generated index and the Claude Code writing harness behind them. CC0; cited via a Software Heritage identifier (CITATION.cff)."
    language: "HTML"
    topics:
      - "ai-agents"
      - "ai-governance"
      - "ai-mediated-diffusion"
      - "authorship"
      - "build-in-public"
      - "cc0"
      - "claude-code"
      - "dev-to"
      - "generative-engine-optimization"
      - "llm"
      - "llm-engineering"
      - "llms-txt"
      - "meditation"
      - "research-ecosystem"
      - "technical-writing"
    stars_fact: 3
    first_seen: null
    last_push: "2026-12-08"
---

# shimo4228

58 pushes across 23 repositories on 17 active days in the last 90 days of public GitHub push activity.

https://github.com/shimo4228
