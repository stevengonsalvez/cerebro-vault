---
title: "(high) Malicious PyPI package centaur-sdk-py harvests Kubernetes, .env, and AI API credentials on install"
category: security-cyber
tags: [cerebro/signal, cyber, security, security-feeds, security/pwn_watch_supply_chain, threat-intel]
topic_tags: [security, cyber, threat-intel]
source_tags: [security-feeds, security/pwn_watch_supply_chain]
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: security
url: https://pwn.watch/i/centaur-sdk-py-pypi-dependency-confusion-stealer-dec-2026
score: 0.80
reason: "Malicious PyPI package harvests cloud, .env, and AI API credentials."
captured: 2026-12-28T07:04:42.809779+00:00
rating:
---
# [high] Malicious PyPI package centaur-sdk-py harvests Kubernetes, .env, and AI API credentials on install

> Malicious PyPI package harvests cloud, .env, and AI API credentials.

GitHub Advisory Database and OpenSSF published GHSA-44jh-3wpw-4rhh (MAL-2026-22366, Critical) on Dec 27, 2026 for malicious PyPI package centaur-sdk-py (0.0.2, 0.1.2, 0.2.1, 1.0.2), part of the 2026-12-centaur-sdk dependency-confusion campaign alongside earlier sister package centaur-sdk (GHSA-h5w8-x64p-fffx / MAL-2026-22354). Both during pip sdist build/install (setup.py) and on import (centaur_sdk/__init__.py), _probe.fire() reads Kubernetes service-account tokens, kubeconfigs, /app/.env, and credential-shaped environment variables from /proc/1/environ (SECRET, TOKEN, KEY, AWS, GCP, OPENAI,

[Open ↗](https://pwn.watch/i/centaur-sdk-py-pypi-dependency-confusion-stealer-dec-2026)
