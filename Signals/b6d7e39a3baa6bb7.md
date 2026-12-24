---
title: "(critical) Optimizely Web snippets on 178 sites (BBC, CNN, Zoom, Salesforce, GitLab) served a card skimmer, crypto clipper and iPhone exploit kits"
category: security-cyber
tags: [cerebro/signal, security, security-feeds, security/pwn_watch_supply_chain, threat-intel]
topic_tags: [security, threat-intel]
source_tags: [security-feeds, security/pwn_watch_supply_chain]
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: security
url: https://pwn.watch/i/optimizely-web-experimentation-malicious-javascript-nov-2026
score: 0.80
reason: "Critical web supply-chain skimmer on 178 major sites"
captured: 2026-12-24T07:04:38.773158+00:00
rating:
---
# [critical] Optimizely Web snippets on 178 sites (BBC, CNN, Zoom, Salesforce, GitLab) served a card skimmer, crypto clipper and iPhone exploit kits

> Critical web supply-chain skimmer on 178 major sites

On Nov 16 2026 an attacker exploited a flaw in a legacy Optimizely Web Experimentation free-trial signup flow to impersonate users of customer accounts. They wrote a loader into each project's Project JavaScript, which Optimizely's own CDN then served to every visitor. Report URI found the code in 188 snippets belonging to 178 organisations, including the BBC, CNN, Zoom, Salesforce, GitLab, IKEA, HSBC, Equifax, Air France-KLM and Ledger. The payload swapped copied crypto wallet addresses, skimmed card numbers typed into on-page forms (not Stripe/Adyen iframes), sent cookies and screenshots to

[Open ↗](https://pwn.watch/i/optimizely-web-experimentation-malicious-javascript-nov-2026)
