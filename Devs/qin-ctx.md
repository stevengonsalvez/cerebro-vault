---
login: "qin-ctx"
name: null
discovered_via: "vault"
discovered_via_all:
  - "vault"
provenance_repos:
  - "volcengine/OpenViking"
admitted: true
low_n: false
repos_populated: false
generated_at: "2026-12-29T07:12:10.233800+00:00"
provenance:
  - "876fe6c1edb8596c"
pushes_per_week: [3, 16, 48, 32, 34, 21, 17, 24, 26, 40, 51, 50, 20]
windows:
  "7d":
    pushes: 25
    distinct_repos: 2
    active_days: 5
    repos_not_owned: 1
    not_owned_basenames: 1
    not_owned_owners: 1
  "30d":
    pushes: 167
    distinct_repos: 9
    active_days: 21
    repos_not_owned: 8
    not_owned_basenames: 1
    not_owned_owners: 8
  "90d":
    pushes: 382
    distinct_repos: 21
    active_days: 55
    repos_not_owned: 19
    not_owned_basenames: 1
    not_owned_owners: 19
automation:
  state: "clear"
  push_per_day: 6.9455
  repo_per_active_day: 0.3818
  not_owned_ratio: 0.9048
  basename_concentration: 0.9524
  shapes:
    - "fork_farm_third_party"
  shape_evidence:
    - "basename concentration 0.9524 (20 of 21 repos share one basename), 19 not owned across 1 basenames — 5 of 5 sampled repos resolved; 5 fork somebody else's repo; upstreams: volcengine/OpenViking"
  cleared_by: "e01-builder"
  cleared_on: "2026-08-26"
  fork_provenance:
    checked: 5
    own_upstream: 0
    third_party: 5
    no_upstream: 0
    unresolved: 0
    truncated: false
    sampled:
      - "akushonkamen/OpenViking"
      - "cocolord/OpenViking"
      - "CodeTerminator666/OpenViking"
      - "CodingYangDev/OpenViking"
      - "ehz0ah/OpenViking"
    upstreams:
      - "volcengine/OpenViking"
  prefilter: "rest_verified"
facets:
  "7d":
    pushes: 25
    distinct_repos: 2
    pushes_per_repo: 12.5000
    active_days: 5
    repos_not_owned: 1
    not_owned_basenames: 1
    not_owned_owners: 1
  "30d":
    pushes: 167
    distinct_repos: 9
    pushes_per_repo: 18.5556
    active_days: 21
    repos_not_owned: 8
    not_owned_basenames: 1
    not_owned_owners: 8
  "90d":
    pushes: 382
    distinct_repos: 21
    pushes_per_repo: 18.1905
    active_days: 55
    repos_not_owned: 19
    not_owned_basenames: 1
    not_owned_owners: 19
reasons:
  - "provenance: 1 vault signal(s) — pass"
  - "activity: 55 active days in 90d — pass"
  - "automation: clear — pass"
repos: []
---

# qin-ctx

382 pushes across 21 repositories on 55 active days in the last 90 days of public GitHub push activity.

https://github.com/qin-ctx
