---
title: "(critical) Manage My Damn Life 0.10.5–0.11.0 unauthenticated admin takeover via password reset OTP (CVE-2026-161571)"
category: security-cyber
tags: [cerebro/signal, cyber, security, security-feeds, security/pwn_watch_patch]
topic_tags: [security, cyber]
source_tags: [security-feeds, security/pwn_watch_patch]
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: security
url: https://pwn.watch/i/manage-my-damn-life-otp-password-reset-ato-cve-2026-161571
score: 0.55
reason: "Critical auth bypass in self-hosted app; niche but severe."
captured: 2026-12-30T07:05:22.953606+00:00
rating:
---
# [critical] Manage My Damn Life 0.10.5–0.11.0 unauthenticated admin takeover via password reset OTP (CVE-2026-161571)

> Critical auth bypass in self-hosted app; niche but severe.

Manage My Damn Life (`intri-in/manage-my-damn-life-nextjs`) versions 0.10.5 before 0.11.1 contain a broken password recovery check in `otpIsValid()` that validates reset codes against stored submission attempts instead of the emailed OTP. Knowing only a username, an unauthenticated attacker can submit the hash of a chosen code to `/api/users/modifypassword` and then submit that code to reset any account's password, including administrators. Fixed in v0.11.1 on Dec 26, 2026. [Caveat: Reported advisories and patch status; not a complete live view of global attacks.]

[Open ↗](https://pwn.watch/i/manage-my-damn-life-otp-password-reset-ato-cve-2026-161571)
