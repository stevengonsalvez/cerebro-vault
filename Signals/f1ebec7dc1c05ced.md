---
title: "v2.1.340"
category: coding-agents-llm
tags: [ai/agents, cerebro/signal, release-notes]
topic_tags: [ai/agents, release-notes]
source_tags: []
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: rss
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.340
score: 0.75
reason: "Claude Code changelog: org-locked effort level, enterprise admin control."
captured: 2026-12-09T07:03:19.826838+00:00
rating:
---
# v2.1.340

> Claude Code changelog: org-locked effort level, enterprise admin control.

<h2>What's changed</h2>
<ul>
<li>Added <code>lockedEffortLevel</code> to managed settings, so admins can lock the effort level for their organization</li>
<li>Added Google sign-in in <code>/login</code> for organizations that use Vertex AI and are managed in Anthropic's Enterprise Admin Console; it's used instead of your own gcloud credentials</li>
<li>Added warnings when a plugin that your organization set up can't be installed, and when <code>claude -p</code> can't save its transcript</li>
<li>Gateway: Added <code>managed.require_loaded_settings</code>, which refuses requests from people who

[Open ↗](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)
