---
type: cerebro-security-catalogue
title: "Security & Cyber"
count: 62
cross_refs: 3
groups: [threat-intelligence, blue-team, red-team, ai-security, reverse-engineering, safeguards]
probed_on: 2026-12-22
---
# Security & Cyber

Curated catalogue of 62 security items (plus 3 cross-references) sourced from `005xz - AI project - code squad claude and codex.md` (work-specific notes excluded). Test only systems you own or have explicit authorisation to assess.

## Threat intelligence (12)

Live incident tracking, advisories, IOCs, and threat research.

- [pwn.watch](https://pwn.watch/): Tracks reported security incidents, breaches, supply-chain events, and vulnerabilities with severity, patch status, and source links.
  - Caveat: Topic pages offer JSON Feed and RSS. Check publication dates and primary reports; not a complete live view of global attacks. | License/access: Terms not specified in note | Source: `005xz:538`
- [Ransomware.live](https://www.ransomware.live/) ([API](https://www.ransomware.live/api)): Tracks ransomware groups' public leak-site victim claims and supporting intelligence.
  - Caveat: Claims and disclosure dates are not independently verified incidents or attack start times. Public v2 API is personal-use and rate-limited (returned HTTP 404 on probed routes 2026-12-22); API Pro requires a free key. robots.txt sets Crawl-delay 5 and ai-train=no. | License/access: Personal use / check business terms | Source: `005xz:539`
- [Track the Hacks](https://trackthehacks.com/): Sourced record of reported cyberattacks, breaches, and outages, including UK and international incidents.
  - Caveat: Includes outages that are not necessarily attacks. HTML-only with no RSS/JSON feed discovered; check attribution and collection permissions before ingestion. | License/access: Terms not verified | Source: `005xz:540`
- [Cloudflare Radar: application-layer security](https://radar.cloudflare.com/security/application-layer): Trends in HTTP attack traffic mitigated by Cloudflare, including application-layer DDoS.
  - Caveat: Network-specific aggregate telemetry, not a complete global view. Page returned HTTP 403 to bot UA; API requires token and terms review. | License/access: Cloudflare terms / API token required | Source: `005xz:541`
- [Shadowserver Dashboard](https://dashboard.shadowserver.org/): Aggregate attack observations, exposed services, and network security statistics from Shadowserver datasets.
  - Caveat: Honeypot and scan observations reflect sensor coverage and do not establish successful compromise. Check data terms before reuse. | License/access: Check Shadowserver data terms | Source: `005xz:542`
- [SANS Internet Storm Center dashboard](https://isc.sans.edu/dashboard.html): Reported network activity, port trends, and security analysis from contributing sensors.
  - Caveat: Counts describe observed reports, not all attacks. RSS feed (rssfeed.xml) is live; check ISC API terms before reuse. | License/access: Check ISC API and data terms | Source: `005xz:543`
- [ThreatFox](https://threatfox.abuse.ch/): Malware-associated indicators of compromise (IOCs) and threat feeds operated by abuse.ch.
  - Caveat: An indicator is not proof of compromise; assess age, confidence, and licensing. Free Auth-Key required for exports and API since 2026-10-21 (legacy export HTTP 410, API HTTP 401 without key). | License/access: abuse.ch Auth-Key required | Source: `005xz:544`
- [Check Point live cyber threat map](https://threatmap.checkpoint.com/): Vendor visualisation of observed malware, phishing, and exploit activity.
  - Caveat: Situational display only; methodology, telemetry coverage, and event timing require verification before operational use. | License/access: Vendor website / terms apply | Source: `005xz:545`
- [Huntress: Rapid Response Rewind 2026](https://www.huntress.com/blog/2026-rapid-response-rewind): One-off vendor incident-response retrospective covering observed 2026 incidents and lessons.
  - Caveat: Pinned as a dated seed_urls article; distinguish vendor claims from independently verified facts. | License/access: Vendor blog post | Source: `005xz:903`
- [BleepingComputer: Cybersecurity](https://www.bleepingcomputer.com/tag/cybersecurity/) ([RSS](https://www.bleepingcomputer.com/feed/)): Ongoing cybersecurity news topic page and official RSS feed.
  - Caveat: Earlier direct fetch returned HTTP 403; robots.txt sets Crawl-delay 1 and blocks ClaudeBot. Official RSS feed only, no article scraping. | License/access: Publisher terms apply | Source: `005xz:904`
- [Beyond ARTEX: AI pentesting tools](https://blog.gitguardian.com/ai-pentesting-tools-beyond-artex/): GitGuardian research surveying agentic security frameworks, secret-handling risks, and exposed operator interfaces.
  - Caveat: Exposure figures reflect historical scan timing, not current state. Capabilities and claims are not independently verified. | License/access: Vendor research blog | Source: `005xz:611`
- **Agentic offensive framework watchlist** *(unlinked)* `[name-only]`: Name-only defensive watchlist recorded from the GitGuardian research article: ScopeWeaver (ARTEX derivative), HexStrike (security-tool integration), RedAmon (agentic testing), Cairn (agent coordination), and CyberStrike (agent harness).
  - Caveat: Unlinked / name-only entry. Not installed or independently tested; verify attribution and isolate any research. | License/access: Unverified (name-only) | Source: `005xz:610`

## Blue team (5)

Defensive deception, detection engineering, agent resilience, and training.

- [Tracebit](https://tracebit.com/): Commercial defensive deception platform using canaries and decoy resources to detect attacker activity.
  - Caveat: Evaluate canary placement, alert fidelity, permissions, and cost; vendor claims not independently tested. | License/access: Commercial | Source: `005xz:587`
- [Acalvio: deception case studies](https://www.acalvio.com/resources/case-studies/): Vendor customer stories on defensive deception deployments across industries.
  - Caveat: Vendor-reported outcomes may not generalise; validate architecture and detection claims independently. | License/access: Vendor case studies | Source: `005xz:588`
- [ARTEX Detection Engineering](https://github.com/ShanHolo/artex-detection-engineering): Defensive research on detecting a simulated ARTEX intrusion across web, cloud identity, AD, endpoints, Kubernetes, and network telemetry (KQL, ES|QL, Sigma, YARA).
  - Caveat: Author-reported synthetic validation; test against benign local telemetry before alerting. Not installed or tested. | License/access: Repo licence undeclared; derived summaries CC BY-NC 4.0 | Source: `005xz:589`
- [ArtexPot](https://github.com/NebuSec/ArtexPot): Research suite of deliberately hostile simulated targets for testing whether autonomous agents handle untrusted content safely.
  - Caveat: Contains active adversarial code. Use only in isolated, explicitly authorised research environments; do not expose to third parties. Not installed or run. | License/access: PolyForm Noncommercial 1.0.0 (no commercial use) | Source: `005xz:590`
- [KC7 Cyber](https://kc7cyber.com/): Interactive cyber-investigation training with fictional cases and realistic logs.
  - Caveat: Training reference, not a continuous news feed. Check account requirements and content rights before automated use. | License/access: Check platform terms | Source: `005xz:905`

## Red team (10)

Authorised reconnaissance, OSINT toolkits, frameworks, and abuse-pattern references.

- [Awesome OSINT List](https://github.com/Astrosp/Awesome-OSINT-List): Curated OSINT directory covering breaches/leaks, reverse search, recon, search engines, trust-safety, AI tools, bug bounty, and threat intelligence.
  - Caveat: Use as a toolbox index for permitted investigations; do not auto-run unknown tools. | License/access: Check linked projects individually | Source: `005xz:566`
- [hackingtool](https://github.com/Z4nzu/hackingtool): All-in-one ethical hacking toolkit indexing 185+ tools across OSINT, web, wireless, AD, cloud, mobile, forensics, payloads, and exploit frameworks.
  - Caveat: Use strictly on owned or explicitly authorised targets. Not installed or tested. | License/access: Check repository licence | Source: `005xz:567`
- [Argus (jasonxtn)](https://github.com/jasonxtn/Argus): Python-powered information gathering and reconnaissance toolkit with a TUI for assessing networks, web apps, and security environments.
  - Caveat: Intended for ethical and educational use with explicit target permission only. | License/access: Check repository licence | Source: `005xz:568`
- [ARGUS (NickQuelloVero)](https://github.com/NickQuelloVero/ARGUS): Terminal-based OSINT and security toolkit bundling 82 tools across recon, exploitation testing, stress testing, phishing simulation, and natural-language tool search.
  - Caveat: Includes high-risk stealth and amplification modes; strictly authorised isolated testing only. Do not run against unauthorised systems. | License/access: Check repository licence | Source: `005xz:569`
- [WebCopilot](https://github.com/h4r5h1t/webcopilot): Automated bug bounty and recon script chaining subdomain enumeration, host filtering, endpoint crawling, gf patterns, and vulnerability scanners.
  - Caveat: Attack-surface mapping for explicitly authorised scopes only. | License/access: Check repository licence | Source: `005xz:570`
- [longfellow-zk](https://github.com/google/longfellow-zk): Google C++ library for zero-knowledge proofs over ISO MDOC, JWT, and W3C Verifiable Credentials.
  - Caveat: Cryptographic research/library reference; review implementation and security proofs before production use. | License/access: Check repository licence | Source: `005xz:571`
- [gmail-account-creator](https://github.com/ShadowHackrs/gmail-account-creator) `[abuse-pattern reference only: do not run]`: Automated Gmail account creation repo featuring anti-detection, phone-verification bypass language, proxies, and 5sim integration.
  - Caveat: ABUSE-PATTERN REFERENCE ONLY. DO NOT RUN or use for account creation. Retained solely for bot and identity-fraud threat modelling. | License/access: Archived / abuse-pattern reference only | Source: `005xz:572`
- [MITRE ATT&CK](https://attack.mitre.org): Knowledge base of real-world adversary tactics, techniques, and procedures for threat modelling, detection coverage, and authorised red/purple-team exercises.
  - Caveat: Mapping coverage does not itself prove effective detection. Consult current MITRE terms before reuse. | License/access: MITRE terms apply | Source: `005xz:575`
- [Operation Phantom32](https://github.com/MehaanM/Operation-Phantom32): ESP32 wireless-security firmware combining monitoring and active testing functions.
  - Caveat: Radio transmissions can disrupt nearby systems; use only with explicit authorisation and applicable legal approval. Not installed or tested. | License/access: MIT | Source: `005xz:581`
- [Claude BugHunter](https://github.com/elementalsouls/Claude-BugHunter): Claude Code skill bundle for security testing, vulnerability triage, and evidence-led reporting across web and infrastructure patterns.
  - Caveat: Authorised in-scope targets only; review skill instructions, external integrations, and credential handling before use. Not installed or tested. | License/access: MIT | Source: `005xz:598`

## AI security (11)

AI pentesting, autonomous security agents, skill scanners, and AI red-teaming guides.

- [AI Red Teaming: The Complete Guide](https://github.com/requie/AI-Red-Teaming-Guide#what-is-ai-red-teaming): Reference guide covering AI-system risk frameworks, agent and tool security, governance, incident response, and defensive architecture.
  - Caveat: Cross-check claims against primary standards; guide promotes commercial products. Reference only; not tested. | License/access: README shows MIT badge, no root licence file detected | Source: `005xz:576`
- [OpenHack](https://github.com/openhackai/OpenHack): AI-assisted security scanner for source-code review and authorised web-application testing, with local dashboard and findings.
  - Caveat: Review source exposure to model providers, target scope, and sandbox isolation before use. Independent validation required. | License/access: AGPL-3.0 | Source: `005xz:577`
- [Decepticon](https://github.com/BitterSecurity/Decepticon): Autonomous red-team agent (former PurpleAILAB repo redirects here; porting to Rust).
  - Caveat: Earlier classification as a deception framework was incorrect. Use only in explicitly authorised, isolated environments. Not installed or tested. | License/access: Apache-2.0 | Source: `005xz:578`
- [ARTEX Ultra](https://github.com/markmini1234/ARTEX-Ultra): ARTEX-derived security research platform adding policy gates and audit features.
  - Caveat: Validate claimed safeguards independently. Project requests isolated, authorised defensive use. Not installed or tested. | License/access: AGPL-3.0 | Source: `005xz:579`
- [Plumb](https://github.com/Exploit-Garbage/Plumb): Multi-agent vulnerability research framework for closed-source software.
  - Caveat: Author-reported disclosures are not independently verified. Restrict evaluation to authorised isolated labs. Not installed or tested. | License/access: Apache-2.0 | Source: `005xz:580`
- [Strix](https://github.com/usestrix/strix) ([Hosted](https://strix.ai)): Open-source multi-agent AI penetration-testing tool running apps dynamically, validating findings with PoCs, and supporting CLI/CI scans.
  - Caveat: Use only on owned or explicitly authorised targets with defined scope. | License/access: Apache-2.0 | Source: `005xz:582`
- [ARTEX](https://github.com/BaaRai/ARTEX): Self-hosted, model-agnostic autonomous penetration-testing platform with planner delegation, scope rules, approval gates, and evidence tracking.
  - Caveat: Validate scope/approval controls independently; isolate execution and protect captured traffic and credentials. Community continuation of Autumn-27/ARTEX. | License/access: AGPL-3.0 | Source: `005xz:583`
- [PentAGI](https://github.com/vxcontrol/pentagi): Autonomous AI-powered penetration-testing system running 20+ security tools in sandboxed Docker with knowledge graph, multi-LLM support, web UI, and APIs.
  - Caveat: Use only on explicitly authorised, isolated targets. Review model-provider data handling. | License/access: Check repository licence | Source: `005xz:584`
- [Shannon](https://github.com/KeygraphHQ/shannon) ([Keygraph](https://keygraph.io)): Autonomous white-box AI pentester for web apps and APIs that analyses source code and validates findings with PoCs.
  - Caveat: XBOW benchmark score is vendor/author-reported. Lite is AGPL-3.0; Pro is commercial. Authorised targets only. | License/access: AGPL-3.0 (Lite) / Commercial (Pro) | Source: `005xz:585`
- [SkillSpector](https://github.com/NVIDIA/SkillSpector): NVIDIA security scanner for AI agent skills checking 68 vulnerability patterns across 17 categories with static and optional LLM analysis, OSV lookups, and SARIF output.
  - Caveat: Review optional LLM-analysis data exposure and baselines before gating CI. | License/access: Check repository licence | Source: `005xz:600`
- [ST3GG](https://github.com/elder-plinius/ST3GG): Research and security-adjacent repository flagged from a token-efficiency batch.
  - Caveat: Inspect repository contents and permissions before use. | License/access: Check repository licence | Source: `005xz:613`

## Reverse engineering (14)

Evidence-led analysis, decompilers, directories, and clean-room reconstruction tools.

- [Chrome DevTools network reference](https://developer.chrome.com/docs/devtools/network/): Official browser network-inspection documentation.
  - Caveat: Use on authorised sessions; avoid retaining cookies, credentials, or sensitive payloads. | License/access: Documentation | Source: `005xz:551`
- [How to Steal (Reverse) Anything](https://x.com/ArchiveExplorer/status/2116917748076834852): Article on evidence-led independent reconstruction of apps, websites, games, devices, video, and business ideas.
  - Caveat: Distinguish observations from inferences; respect permissions, copyrights, terms, and privacy. Claims not independently reproduced. | License/access: Social post / article | Source: `005xz:552`
- [awesome-reverse-engineered](https://github.com/alexgaoth/awesome-reverse-engineered): Directory of projects that independently reimplement existing software, protocols, and formats.
  - Caveat: Linked projects carry separate licences; verify each before reuse. | License/access: MIT (directory) | Source: `005xz:553`
- [awesome-reverse-engineering](https://github.com/morluto/awesome-reverse-engineering): Curated reverse-engineering tools and educational resources (distinct from Awesome REA and awesome-reverse-engineered).
  - Caveat: Linked resources carry separate licences and terms. | License/access: CC0 (directory) | Source: `005xz:554`
- [replica-skill](https://github.com/Jakeschincariol/replica-skill): Agent skills for studying application behaviour, independent implementation, and testing.
  - Caveat: Review instructions and permissions; preserve original assets and respect applicable rights. | License/access: MIT | Source: `005xz:555`
- [leanrea](https://github.com/aicodeking/leanrea): Lightweight reverse-engineering agent skill using external command-line analysis tools.
  - Caveat: Performance comparisons with REA are author-reported; review install and execution permissions. | License/access: MIT | Source: `005xz:556`
- [reverify](https://github.com/2akouwu/reverify): Evidence-based checking workflow intended to test agent claims against deterministic tools.
  - Caveat: Validate actual coverage and integrations before reliance. | License/access: MIT | Source: `005xz:557`
- [ILSpy](https://github.com/icsharpcode/ILSpy): .NET assembly inspection and decompilation tool.
  - Caveat: Use only on owned or explicitly authorised assemblies. | License/access: MIT | Source: `005xz:558`
- [jadx](https://github.com/skylot/jadx): Android DEX-to-Java decompiler.
  - Caveat: Reconstructed source may be incomplete or inaccurate; authorised targets only. | License/access: Apache-2.0 | Source: `005xz:559`
- [ASC](https://github.com/MG1937/ASC): Agent-oriented Android decompiler.
  - Caveat: Speed and compatibility claims are unverified. | License/access: Apache-2.0 | Source: `005xz:560`
- [re-skill](https://github.com/vgrichina/re-skill): Agent skill for studying retro games and creating independent ports.
  - Caveat: Check original game, asset, and platform rights before use or distribution. | License/access: MIT | Source: `005xz:561`
- [Craft Anything](https://github.com/storytold/craft-anything): Rust desktop, CLI, and MCP toolkit for inspecting websites, apps, and games with clean-room and deep analysis modes.
  - Caveat: Early alpha; clean-room mode is not an OS sandbox. Use only on authorised targets and review copyright, trademarks, and credentials. | License/access: MIT OR Apache-2.0 | Source: `005xz:562`
- [Awesome REA](https://github.com/reacher-z/Awesome-REA): Searchable collection of reverse-engineering tools, case studies, papers, and agent/MCP resources with structured exports.
  - Caveat: Distinguish reviewed entries from unreviewed repository index; verify individual project licences and authorisation. | License/access: MIT (collection) | Source: `005xz:563`
- [REA: Reverse Engineer Anything](https://github.com/morluto/rea): Agent-native investigation toolkit (CLI, MCP, routing skill, evidence records, source-map reconstruction, Hopper/Ghidra static analysis).
  - Caveat: Requires Node 22.19+; run dry-run setup before installing integrations. Analyse only owned or explicitly authorised software. | License/access: MIT | Source: `005xz:564`

## Safeguards (10)

Workload identity, secrets scanning, security-audit skills, and runtime guardrails.

- [Workload Authorization Grant (WAG)](https://claude.com/resources/articles/workload-authorization-grant): Proposed IETF OAuth-based mechanism for agent-specific workload identity and scoped service access using short-lived credentials exchanged for scoped tokens.
  - Caveat: Beta support described in article; verify provider support, delegation semantics, token lifetimes, and revocation before adopting for fleet identity. Not configured or tested. | License/access: Article / draft proposal | Source: `005xz:594`
- [Ghost Security Skills](https://github.com/ghostsecurity/skills): AI-native app security skills for Claude Code covering repo context, dependency scanning, secrets scanning, and code security analysis.
  - Caveat: Review plugin permissions and external integrations before installation. | License/access: Check repository licence | Source: `005xz:595`
- [Cloudflare security-audit](https://github.com/cloudflare/security-audit-skill): Coding-agent security audit skill orchestrating recon, coverage-led hunting, candidate disproof, evidence verification, and target-neutral reporting.
  - Caveat: Keeps confirmed, needs_validation, and rejected distinct. Owned or authorised codebases only; retain human review before remediation or disclosure. | License/access: Check repository licence | Source: `005xz:599`
- [CrabTrap](https://github.com/brexhq/CrabTrap): Brex Rust security scanner for detecting leaked secrets and credential material in code, logs, and package registries.
  - Caveat: Evaluate as a pre-commit or CI guardrail alongside existing secret scanners. | License/access: Check repository licence | Source: `005xz:601`
- [Kontext CLI](https://github.com/kontext-security/kontext-cli): Security and context CLI candidate.
  - Caveat: Inspect features, permissions, and licence before use. | License/access: Check repository licence | Source: `005xz:602`
- [Hacksplaining: XXE OpenID lesson](https://www.hacksplaining.com/lessons/xml-external-entities/open-id): Interactive lesson covering XXE vulnerabilities in OpenID flows; reference format for security training.
  - Caveat: Educational reference only. | License/access: Website terms apply | Source: `005xz:603`
- **AgentKeys** *(unlinked)* `[name-only]`: Secure service access for AI agents using proxy tokens.
  - Caveat: Unlinked / name-only entry in source note; verify official repository and terms before evaluation. | License/access: Unverified (name-only) | Source: `005xz:604`
- **Clawsec** *(unlinked)* `[name-only]`: Open-source security guardrails that intercept tool calls and block risky actions.
  - Caveat: Unlinked / name-only entry in source note; verify official repository and terms before evaluation. | License/access: Unverified (name-only) | Source: `005xz:605`
- **Keychains.dev** *(unlinked)* `[name-only]`: Credential delegation for AI agents with revocable permissions.
  - Caveat: Unlinked / name-only entry in source note; verify official repository and terms before evaluation. | License/access: Unverified (name-only) | Source: `005xz:606`
- **Oktsec** *(unlinked)* `[name-only]`: Runtime security layer for AI agents and MCP toolchains.
  - Caveat: Unlinked / name-only entry in source note; verify official repository and terms before evaluation. | License/access: Unverified (name-only) | Source: `005xz:607`

## Cross-references (3)

Mixed-purpose tools whose primary entries sit outside `## Security` in the source note.

- [Promptfoo](https://www.promptfoo.dev/docs/intro/) (`ai-security`, primary: Evals, code review & verification): Open-source LLM eval and red-team framework for prompts, models, RAG pipelines, agents, and guardrails. Caveat: Note in source states Promptfoo is now part of OpenAI; review licence and data handling before CI use. Source: `005xz:494`
- [Sniffnet](https://github.com/GyulyVGC/sniffnet) (`blue-team`, primary: Backup / ops (infrastructure monitoring)): Cross-platform desktop network monitor for adapter traffic, per-program bandwidth, live charts, PCAP import/export, and IPFIX flow data. Caveat: Requires capture permissions; capture only authorised traffic and protect packet data. Apache-2.0. Source: `005xz:659`
- [Sandbox SDK](https://github.com/opencoredev/sandbox-sdk) (`safeguards`, primary: Infra & execution (sandboxes)): TypeScript interface for creating sandboxes, executing commands, and managing files across cloud providers and Docker, with MCP support. Caveat: In-memory provider is a test fake, not a security sandbox. Review isolation, permissions, secrets, and cleanup. MIT. Source: `005xz:618`

## Live feed status

Verified 2026-12-22 with conservative requests and robots/terms checks.

| Source | Status | Endpoint | Notes |
|---|---|---|---|
| pwn.watch (patch, breach, supply-chain) | `enabled` | https://pwn.watch/feed.json | JSON Feed 1.1 and RSS 2.0 return HTTP 200. robots.txt allows /. llms.txt notes plain static files, no auth, no rate limits. |
| Ransomware.live (RSS) | `enabled` | https://www.ransomware.live/rss.xml | RSS 2.0 returns HTTP 200 (9 items). robots.txt sets Crawl-delay: 5 and Content-Signal: ai-train=no. v2 API endpoints (/v2/recentvictims, /v2/stats) returned HTTP 404 on 2026-12-22; API Pro requires a free key. Claims are unverified leak-site posts. |
| SANS Internet Storm Center (RSS) | `enabled` | https://isc.sans.edu/rssfeed.xml | RSS 2.0 returns HTTP 200 (10 items). /api/infocon returns XML status. /api/infocon?json returned HTML fallback. |
| BleepingComputer Cybersecurity (RSS) | `enabled` | https://www.bleepingcomputer.com/feed/ | Official RSS returns HTTP 200 (15 items). robots.txt sets Crawl-delay: 1 and disallows ClaudeBot; RSS only with skip_extract, no article scraping. |
| Huntress Rapid Response Rewind 2026 | `enabled` | https://www.huntress.com/blog/2026-rapid-response-rewind | HTTP 200. Added as a one-off pinned item in seed_urls. |
| ThreatFox (abuse.ch) | `disabled` | https://threatfox-api.abuse.ch/api/v1/ | Legacy export returns HTTP 410 Gone (Auth-Key required since 2026-10-21). API returns HTTP 401 without Auth-Key. Adapter implemented; skips cleanly until THREATFOX_AUTH_KEY is set. |
| Track the Hacks | `skipped` | https://trackthehacks.com/ | Homepage returns HTTP 200 HTML; robots.txt, sitemap.xml, /feed/, and /rss.xml all return HTTP 404. No feed or collection terms verified; do not scrape. |
| Cloudflare Radar (application-layer security) | `skipped` | https://radar.cloudflare.com/security/application-layer | Page returns HTTP 403; API returns HTTP 400 without Cloudflare Radar API token and query params. |
| Shadowserver Dashboard | `skipped` | https://dashboard.shadowserver.org/ | Dashboard returns HTTP 200 HTML with no public RSS/JSON feed link discovered. |
| KC7 Cyber | `skipped` | https://kc7cyber.com/ | Interactive training platform (HTTP 200), not a continuous news feed. Catalogued under Blue team. |
