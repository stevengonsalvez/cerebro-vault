---
title: "(high) Twenty CRM < 2.38.0 lets non-admin members mint Admin API keys (CVE-2026-161340 / GHSA-49pw-29qc-62qx)"
category: security-cyber
tags: [cerebro/signal, cyber, security, security-feeds, security/pwn_watch_patch]
topic_tags: [security, cyber]
source_tags: [security-feeds, security/pwn_watch_patch]
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: security
url: https://pwn.watch/i/twenty-crm-api-key-role-privesc-cve-2026-161340
score: 0.55
reason: "Privilege escalation CVE in CRM API keys"
captured: 2026-12-29T07:04:42.953627+00:00
rating:
---
# [high] Twenty CRM < 2.38.0 lets non-admin members mint Admin API keys (CVE-2026-161340 / GHSA-49pw-29qc-62qx)

> Privilege escalation CVE in CRM API keys

Twenty CRM versions before 2.38.0 contain a privilege escalation flaw in ApiKeyResolver where the createApiKey and assignRoleToApiKey mutations checked only API_KEYS_AND_WEBHOOKS instead of role-management permissions. Any workspace member with API_KEYS_AND_WEBHOOKS could bind an Admin role to a new API key to modify roles, read all workspace records, and change workspace settings. Fixed in v2.38.0 (commit ae576a77); published on NVD and GHSA on Dec 29, 2026. [Caveat: Reported advisories and patch status; not a complete live view of global attacks.]

[Open ↗](https://pwn.watch/i/twenty-crm-api-key-role-privesc-cve-2026-161340)
