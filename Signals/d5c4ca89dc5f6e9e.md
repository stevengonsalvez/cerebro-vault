---
title: "(critical) Citrix XenMobile Server actively exploited via Apache Axis 1.4 RCE (CVE-2026-90436, CTX697472)"
category: security-cyber
tags: [cerebro/signal, cyber, security, security-feeds, security/pwn_watch_patch, threat-intel]
topic_tags: [security, cyber, threat-intel]
source_tags: [security-feeds, security/pwn_watch_patch]
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: security
url: https://pwn.watch/i/citrix-xenmobile-server-axis-rce-cve-2026-90436
score: 0.80
reason: "Actively exploited critical RCE; patch-now threat intel"
captured: 2026-12-29T07:04:42.953659+00:00
rating:
---
# [critical] Citrix XenMobile Server actively exploited via Apache Axis 1.4 RCE (CVE-2026-90436, CTX697472)

> Actively exploited critical RCE; patch-now threat intel

On December 28, 2026, Cloud Software Group published security bulletin CTX697472 confirming active exploitation of CVE-2026-90436 (CVSS 3.1 9.8 Critical, CWE-470) against unmitigated on-premises Citrix Endpoint Management (XenMobile Server) deployments — the same end-of-life Apache Axis 1.4 SOAP-fault deserialization flaw exploited to breach Citrix's hosted CEM cloud service on December 24. A crafted SOAP `<Fault>` containing `<detail><exceptionName>` triggers unauthenticated remote class loading and instantiation before authentication runs. Admins must install the specific **Hotfix** builds —

[Open ↗](https://pwn.watch/i/citrix-xenmobile-server-axis-rce-cve-2026-90436)
