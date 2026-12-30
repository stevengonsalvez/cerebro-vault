---
login: "jlowin"
name: null
discovered_via: "vault"
discovered_via_all:
  - "vault"
provenance_repos:
  - "PrefectHQ/fastmcp"
admitted: true
low_n: false
repos_populated: true
generated_at: "2026-12-30T07:12:48.375297+00:00"
provenance:
  - "2bd11e9b6557176e"
pushes_per_week: [106, 40, 0, 35, 0, 0, 0, 2, 5, 0, 29, 0, 25]
windows:
  "7d":
    pushes: 25
    distinct_repos: 3
    active_days: 3
    repos_not_owned: 2
    not_owned_basenames: 2
    not_owned_owners: 2
  "30d":
    pushes: 54
    distinct_repos: 4
    active_days: 5
    repos_not_owned: 3
    not_owned_basenames: 3
    not_owned_owners: 2
  "90d":
    pushes: 242
    distinct_repos: 18
    active_days: 16
    repos_not_owned: 16
    not_owned_basenames: 3
    not_owned_owners: 15
automation:
  state: "clear"
  push_per_day: 15.1250
  repo_per_active_day: 1.1250
  not_owned_ratio: 0.8889
  basename_concentration: 0.6111
  shapes:
    - "high_push_rate"
    - "fork_farm"
  shape_evidence:
    - "15.12 pushes per active day over 90d (242 pushes / 16 active days), above the 15 review line"
    - "basename concentration 0.6111 (11 of 18 repos share one basename), 16 not owned across 3 basenames"
  cleared_by: "e01-builder"
  cleared_on: "2026-08-26"
  fork_provenance:
    checked: 4
    own_upstream: 0
    third_party: 4
    no_upstream: 0
    unresolved: 1
    truncated: false
    sampled:
      - "Amazinghorseli/fastmcp"
      - "asasemahmed/fastmcp"
      - "Ashfaqbs/fastmcp"
      - "BlueX888/fastmcp"
      - "FanouZeng-TT/fastmcp"
    upstreams:
      - "PrefectHQ/fastmcp"
  prefilter: "rest_verified"
facets:
  "7d":
    pushes: 25
    distinct_repos: 3
    pushes_per_repo: 8.3333
    active_days: 3
    repos_not_owned: 2
    not_owned_basenames: 2
    not_owned_owners: 2
  "30d":
    pushes: 54
    distinct_repos: 4
    pushes_per_repo: 13.5000
    active_days: 5
    repos_not_owned: 3
    not_owned_basenames: 3
    not_owned_owners: 2
  "90d":
    pushes: 242
    distinct_repos: 18
    pushes_per_repo: 13.4444
    active_days: 16
    repos_not_owned: 16
    not_owned_basenames: 3
    not_owned_owners: 15
reasons:
  - "provenance: 1 vault signal(s) — pass"
  - "activity: 16 active days in 90d — pass"
  - "automation: clear — pass"
repos:
  - name: "vibecheck"
    title: "vibecheck"
    description: "✨✅ The easiest decisions your code will ever make."
    language: "Python"
    topics:
      - "ai"
      - "decision-model"
      - "jev"
      - "llm"
      - "python"
    stars_fact: 45
    first_seen: null
    last_push: "2026-09-24"
  - name: "copychat"
    title: "copychat"
    description: "📋💬 Simple code-to-context utility"
    language: "Python"
    topics:
      - "ai"
      - "aiengineering"
      - "llm"
      - "prompt"
    stars_fact: 56
    first_seen: null
    last_push: "2025-06-19"
  - name: "ai-labeler"
    title: "ai-labeler"
    description: null
    language: "Python"
    topics: []
    stars_fact: 28
    first_seen: null
    last_push: "2024-12-03"
  - name: "git-sync"
    title: "git-sync"
    description: "A command for periodically syncing a git repository"
    language: "Python"
    topics: []
    stars_fact: 29
    first_seen: null
    last_push: "2023-10-20"
  - name: "prefect-experiments"
    title: "prefect-experiments"
    description: null
    language: "Python"
    topics: []
    stars_fact: 6
    first_seen: null
    last_push: "2024-04-22"
  - name: "claude-wt"
    title: "claude-wt"
    description: "🌴 Simple utility for managing parallel Claude Code instances"
    language: "Python"
    topics:
      - "agent"
      - "claude"
      - "claude-ai"
      - "claude-code"
    stars_fact: 45
    first_seen: null
    last_push: "2025-07-07"
---

# jlowin

242 pushes across 18 repositories on 16 active days in the last 90 days of public GitHub push activity.

https://github.com/jlowin
