---
title: "(critical) Cacti 1.2.0–1.2.31 unauthenticated auth bypass lets attackers create admin accounts on nginx + PHP-FPM"
category: security-cyber
tags: [cerebro/signal, cyber, security, security-feeds, security/pwn_watch_patch]
topic_tags: [security, cyber]
source_tags: [security-feeds, security/pwn_watch_patch]
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: security
url: https://pwn.watch/i/cacti-nginx-auth-bypass-admin-account-ghsa-qpc4-4j9q-wc9g
score: 0.90
reason: "Critical unauth admin-creation bypass, CVSS 9.8; must-read"
captured: 2026-12-28T07:04:39.613569+00:00
rating:
---
# [critical] Cacti 1.2.0–1.2.31 unauthenticated auth bypass lets attackers create admin accounts on nginx + PHP-FPM

> Critical unauth admin-creation bypass, CVSS 9.8; must-read

A critical authentication bypass (GHSA-qpc4-4j9q-wc9g, CVSS 3.1: 9.8) in Cacti 1.2.0 through 1.2.31 (and develop) allows an unauthenticated remote attacker to create a permanent administrator account and read monitored devices' SNMP community strings when Cacti runs behind nginx and PHP-FPM without verifying that the requested PHP file exists (and with cgi.fix_pathinfo enabled). Because include/auth.php skips login checks based on basename($_SERVER['SCRIPT_NAME']), requesting /cacti/user_admin.php/logout.php/ causes PHP-FPM to execute user_admin.php while Cacti treats the request as the unauth

[Open ↗](https://pwn.watch/i/cacti-nginx-auth-bypass-admin-account-ghsa-qpc4-4j9q-wc9g)
