---
title: "(critical) Malware advisory GHSA-h7vp-6jqg-xxgm flags npm package epismo version 1.42.0"
category: security-cyber
tags: [cerebro/signal, security, security-feeds, security/pwn_watch_supply_chain, threat-intel]
topic_tags: [security, threat-intel]
source_tags: [security-feeds, security/pwn_watch_supply_chain]
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: security
url: https://pwn.watch/i/epismo-npm-malware-ghsa-h7vp-6jqg-xxgm
score: 0.80
reason: "Critical npm malware advisory on CLI package; supply-chain IOC."
captured: 2026-12-27T07:04:40.724636+00:00
rating:
---
# [critical] Malware advisory GHSA-h7vp-6jqg-xxgm flags npm package epismo version 1.42.0

> Critical npm malware advisory on CLI package; supply-chain IOC.

GitHub Advisory Database published critical malware advisory GHSA-h7vp-6jqg-xxgm (CWE-506 Embedded Malicious Code) on Dec 26, 2026 targeting version 1.42.0 of the npm package epismo (native CLI for Epismo, ~1,566 weekly downloads). npm has removed the 1.42.0 tarball (registry returns HTTP 404) while newer releases 1.42.1–1.42.4 remain published via GitHub Actions OIDC trusted publishing. The advisory instructs anyone who installed or ran version 1.42.0 to treat the machine as fully compromised and rotate all stored secrets and keys. [Caveat: Supply-chain advisories and malicious package report

[Open ↗](https://pwn.watch/i/epismo-npm-malware-ghsa-h7vp-6jqg-xxgm)
