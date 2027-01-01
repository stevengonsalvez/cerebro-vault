---
title: "(critical) Fast DDS static discovery flaw risks remote code execution"
category: security-cyber
tags: [cerebro/signal, cyber, security, security-feeds, security/pwn_watch_patch]
topic_tags: [security, cyber]
source_tags: [security-feeds, security/pwn_watch_patch]
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: security
url: https://pwn.watch/i/fast-dds-cve-2026-162631
score: 0.60
reason: "Unauthenticated memory corruption in Fast DDS; RCE possible, CVE-class."
captured: 2027-01-01T07:03:02.262520+00:00
rating:
---
# [critical] Fast DDS static discovery flaw risks remote code execution

> Unauthenticated memory corruption in Fast DDS; RCE possible, CVE-class.

An unauthenticated sender on the discovery network can corrupt stack memory when Static Endpoint Discovery is enabled. A participant can crash, with code execution also possible. [Caveat: Reported advisories and patch status; not a complete live view of global attacks.]

[Open ↗](https://pwn.watch/i/fast-dds-cve-2026-162631)
