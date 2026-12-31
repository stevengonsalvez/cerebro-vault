---
login: "esengine"
name: null
discovered_via: "vault"
discovered_via_all:
  - "vault"
provenance_repos:
  - "esengine/DeepSeek-Reasonix"
admitted: true
low_n: false
repos_populated: true
generated_at: "2026-12-31T07:07:24.367357+00:00"
provenance:
  - "b5590ec052a4f771"
pushes_per_week: [423, 813, 599, 428, 135, 148, 139, 168, 482, 424, 304, 64, 2]
windows:
  "7d":
    pushes: 2
    distinct_repos: 1
    active_days: 2
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "30d":
    pushes: 944
    distinct_repos: 4
    active_days: 25
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "90d":
    pushes: 4129
    distinct_repos: 23
    active_days: 85
    repos_not_owned: 15
    not_owned_basenames: 3
    not_owned_owners: 15
automation:
  state: "clear"
  push_per_day: 48.5765
  repo_per_active_day: 0.2706
  not_owned_ratio: 0.6522
  basename_concentration: 0.6087
  shapes:
    - "high_push_rate"
    - "fork_farm"
  shape_evidence:
    - "48.58 pushes per active day over 90d (4129 pushes / 85 active days), above the 15 review line"
    - "basename concentration 0.6087 (14 of 23 repos share one basename), 15 not owned across 3 basenames"
  cleared_by: "e01-builder"
  cleared_on: "2026-08-26"
  fork_provenance:
    checked: 4
    own_upstream: 4
    third_party: 0
    no_upstream: 0
    unresolved: 1
    truncated: false
    sampled:
      - "boscocp/DeepSeek-Reasonix"
      - "chuiwenwei/DeepSeek-Reasonix"
      - "Guan0923/DeepSeek-Reasonix"
      - "Harbor404/DeepSeek-Reasonix"
      - "imcreazy/DeepSeek-Reasonix"
    upstreams:
      - "esengine/DeepSeek-Reasonix"
  prefilter: "rest_verified"
facets:
  "7d":
    pushes: 2
    distinct_repos: 1
    pushes_per_repo: 2.0000
    active_days: 2
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "30d":
    pushes: 944
    distinct_repos: 4
    pushes_per_repo: 236.0000
    active_days: 25
    repos_not_owned: 0
    not_owned_basenames: 0
    not_owned_owners: 0
  "90d":
    pushes: 4129
    distinct_repos: 23
    pushes_per_repo: 179.5217
    active_days: 85
    repos_not_owned: 15
    not_owned_basenames: 3
    not_owned_owners: 15
reasons:
  - "provenance: 1 vault signal(s) — pass"
  - "activity: 85 active days in 90d — pass"
  - "automation: clear — pass"
repos:
  - name: "estella"
    title: "estella"
    description: "A fast 2D and 3D game engine — TypeScript SDK, C++/WebAssembly core, visual editor. Ship one project to web, desktop, WeChat MiniGames, playable ads, and native Android / iOS."
    language: "TypeScript"
    topics:
      - "2d-game-engine"
      - "3d"
      - "3d-game-engine"
      - "android"
      - "cpp"
      - "ecs"
      - "game-editor"
      - "game-engine"
      - "gamedev"
      - "ios"
      - "typescript"
      - "webassembly"
      - "webgl"
      - "webgpu"
      - "wechat-minigame"
    stars_fact: 1366
    first_seen: null
    last_push: "2026-12-24"
  - name: "estella-compiler"
    title: "estella-compiler"
    description: "Estella's AOT compiler: a typed TypeScript subset to C, through EIR and a reference interpreter. Engine-agnostic: an engine installs its facts."
    language: "TypeScript"
    topics: []
    stars_fact: 1
    first_seen: null
    last_push: "2026-12-22"
  - name: "estella-mcp-server"
    title: "estella-mcp-server"
    description: "MCP server for AI-assisted editing in the Estella game engine editor"
    language: "TypeScript"
    topics: []
    stars_fact: 6
    first_seen: null
    last_push: "2026-03-18"
  - name: "homebrew-kite"
    title: "homebrew-kite"
    description: "Homebrew tap for Kite, the terminal app"
    language: "Ruby"
    topics: []
    stars_fact: 0
    first_seen: null
    last_push: "2026-12-02"
  - name: "estella-space-frigate"
    title: "estella-space-frigate"
    description: "A 3D space game where every model, texture, sound and the HUD comes from recipes, baked in your browser - play it in one 3.4 MB HTML file. Made with the Estella engine."
    language: "TypeScript"
    topics:
      - "estella"
      - "game"
      - "procedural"
    stars_fact: 2
    first_seen: null
    last_push: "2026-12-08"
  - name: "homebrew-reasonix"
    title: "homebrew-reasonix"
    description: "Homebrew tap for Reasonix — the cache-first DeepSeek coding agent."
    language: "Ruby"
    topics: []
    stars_fact: 3
    first_seen: null
    last_push: "2026-11-12"
---

# esengine

4129 pushes across 23 repositories on 85 active days in the last 90 days of public GitHub push activity.

https://github.com/esengine
