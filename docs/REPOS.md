# Atlas repository map

> Compiled 2026-11-14 from this workflow's repository sweep: the Forgejo API at git.atlascorporation.org (token auth, user `chaib`), the GitHub API for `atlasshb` and `Atlas-Corporation-Org`, and the doc cards written for the previously undocumented Forgejo repos. Row counts in the tables below were machine-verified after assembly; no secrets are included.

**Landscape in one line:** canonical development lives on the self-hosted Forgejo at `git.atlascorporation.org` (129 repos); GitHub (`atlasshb` personal + `Atlas-Corporation-Org`) is the off-site/company tier (154 + 67 repos); `git.atlascorporation.nl` is a dead Cloudflare-proxied shell with no git server behind it.

## 1. Forgejo — git.atlascorporation.org (canonical)

Self-hosted Forgejo/Gitea-style server; repo owners observed: `atlas`, `atlas-admin`, `chaib`, `aihub`, `aihub-archive`. The sweep counted **129 repos total** and reported that **all 37 public repos have descriptions**; it itemized 30 repos with descriptions plus the 8 without. Of those 8 undocumented repos (all private, all under `chaib`), 7 were documented via doc cards on 2026-11-14; `chaib/corp-site` is the eighth and still has no description (its sweep slot was consumed by a parser artifact — see note below the table). The remaining ~91 repos (including 21 more `aihub-archive/*` mirrors) were not itemized in the inventory.

| Repo | Visibility | Purpose | Last update |
|---|---|---|---|
| `aihub/.github` | public | AI Hub profile README | 2026-08-19 |
| `aihub/secondbrain` | private | Local-first, privacy-scrubbing personal RAG memory — Ollama + sqlite-vec, hybrid dense+BM25 recall | 2026-07-19 |
| `aihub-archive/gh-mesh-llm-mesh-llm` | public | Archived from github.com/Mesh-LLM/mesh-llm (shared in AI Hub group); 21 more `aihub-archive/*` mirrors exist | 2026-11-13 |
| `atlas/.github` | public | Atlas open-source profile | 2026-08-19 |
| `atlas/atlas-integrations` | public | Small, single-purpose bridges connecting self-hosted apps (EnableBanking to Firefly, Wake-on-LAN, freshness guard, notify) | 2026-09-10 |
| `atlas/atlas-invoice-api` | public | Turn supplier-invoice PDFs into Odoo draft vendor bills (loopback FastAPI bridge) | 2026-09-13 |
| `atlas/atlas-notify` | public | One notifier for ntfy, WhatsApp and email | 2026-09-13 |
| `atlas/atlas-odoo-complies-connector` | public | Durable Odoo 19 connector for the Complies ERP API: real cost, sellability and a VAT-correct price floor | 2026-09-10 |
| `atlas/atlas-odoo-exact` | public | Odoo 19 <-> Exact Online connector: direct REST + OAuth for invoices, partners and journals | 2026-09-10 |
| `atlas/atlas-pos-public` | public | Atlas POS OSS research + components (de-identified) | 2026-09-21 |
| `atlas/atlas-secondbrain` | public | Local-first, privacy-scrubbing RAG memory over your own documents (sqlite-vec + Ollama) | 2026-09-10 |
| `atlas/plexus` | public | Plexus — the open entity hub: deterministically link every system you run into one queryable knowledge graph, expose it to AI agents over MCP | 2026-08-19 |
| `chaib/atlas-agent-org` | public | Atlas agent organisation: department threads, master orchestrator prompt, launch scripts, Odoo task bridge, swarm journal + memory consolidation | 2026-08-19 |
| `chaib/atlas-docs` | public | Atlas Corporation documentation hub — AI-first operations knowledge base | 2026-11-08 |
| `chaib/atlas-fleet` | public | Atlas Corporation fleet orchestration — managed infrastructure for AI operations | 2026-08-19 |
| `chaib/atlas-reach` | public | Atlas Reach 3D spatial command center | 2026-10-24 |
| `chaib/atlas-sbhb` | public | Second brain home base — Atlas OS pipeline + council docs | 2026-08-19 |
| `chaib/ideomachy` | public | Ideomachy — self-hosted AI-moderated debate arena (Discourse + n8n + LLM) | 2026-09-08 |
| `chaib/atlas-assistant` | private | Atlas mail pipeline: server-side Sieve triage, digest, and Odoo/ntfy actions | 2026-10-31 |
| `chaib/atlas-brigade` | private | Atlas Brigade: gated, propose-only agent runner for running a small company | 2026-10-03 |
| `chaib/atlas-handoffs` | private | ATLAS handoff notes (ops/ + incidents/) from /root/basic-memory | 2026-10-15 |
| `chaib/atlas-infra-config` | private | atlas-01:/opt/atlas/infra-config (server repo, created 2026-09-13) | 2026-10-28 |
| `chaib/atlas-mailsync` | private | atlas-01:/opt/atlas/mailsync (server repo, created 2026-09-13) | 2026-10-31 |
| `chaib/atlas-pay` | private | Atlas payment webhook (Mollie) — secrets via env only | 2026-11-05 |
| `chaib/atlas-supplier-guards` | private | Gobytes margin guard, Troostwijk stock itemization, unified cost/margin CLI | 2026-11-03 |
| `chaib/atlas-swarm-mesh` | private | ATLAS swarm mesh: inter-agent protocol, task bus, handoffs | 2026-10-28 |
| `chaib/atlas-wiki-private` | private | Atlas Corporation private vault — operator-only | 2026-10-28 |
| `chaib/atlas-work` | private | Client automation workspaces (never mirror) | 2026-10-31 |
| `chaib/atlascorp-site` | private | atlascorporation.nl atlascorp-site (auto-baselined 2026-07-10) | 2026-11-03 |
| `chaib/cerebras` | private | Cerebras — Atlas ops cockpit (Phase 0: Pulse + gated self-heal) | 2026-10-31 |
| `chaib/atlas-caddy` † | private | Versioned Caddy reverse-proxy config for the Atlas stack: one Caddyfile (134 site blocks, 3 snippets) routing TLS for ~134 sites/services, plus a central-staging port registry | 2026-10-15 |
| `chaib/atlas-odoo-bridge` † | private | Python bridge scripts on atlas-01 (/opt/atlas/odoo_bridge) connecting Odoo (XML-RPC) to the AtlasWorks WooCommerce shop and supplier pipelines (Complies dropship ordering, Maxicom/Gobytes catalogs, pricing) | 2026-10-31 (main HEAD `5a713836`) |
| `chaib/atlas-ops` † | private | Server ops scripts for atlas-01: nightly DB dumps (`db_dump.sh`), restic backup chain (`run_backup.sh`), root-disk watchdog (`disk_watch.sh`) | not captured (card dated 2026-11-14 notes atlas-01 decommissioned) |
| `chaib/atlas-os-surfaces` † | private | Operator dashboard surfaces on atlas-01 — REACH map app, ops portal, 5-minute data feeds — deployed to live paths via `./deploy.sh` | 2026-09-14 |
| `chaib/atlas-partner-api` † | private | FastAPI service: HMAC-scoped intake for partner invoices/fee statements/events, plus a PinPortal Partner-API v1 pull client, email bridge and rebill tooling | 2026-10-15 (last push `9ed67a7`) |
| `chaib/atlas-scripts` † | private | Operational utility scripts for the Atlas stack at /opt/atlas/scripts/ on atlas-01 (API bridges, investigations, onboarding, import jobs) | not captured (host offline during card) |
| `chaib/atlas-woo` † | private | Not determinable this sweep: no local checkout, no memory notes, no readable GitHub mirror (API 404 at card time); Forgejo host unreachable when the card was written | not captured (host offline during card) |
| `chaib/corp-site` ‡ | private | — (still undocumented; see note below) | not captured |

† Purpose from the 2026-11-14 doc cards, not from the Forgejo API (these repos had empty descriptions in the sweep).

‡ The sweep's 8th "undocumented" slot was a parser artifact: the doc-writer received the audit header line (`8 of 129 total repos have an empty description (undocumented):`) as a repo name and rightly wrote no README for it. The real 8th repo is `chaib/corp-site`, which got no card. Its GitHub mirror `atlasshb/corp-site` says only "Backup mirror of git.atlascorporation.org/chaib/corp-site" and the org copy `Atlas-Corporation-Org/corp-site` says "Atlas internal - corp-site" — i.e. corporate-site config — but no Forgejo description or update date was captured.

**Access (Forgejo).** Push auth: HTTPS token for user `chaib` in `~/.git-credentials` for host git.atlascorporation.org (40-char token; secret not printed). Verified working: `/api/v1/user` returned `login=chaib, is_admin=true`; `/api/v1/user/repos` returned HTTP 200. Cloudflare in front of this host rejects non-curl TLS signatures (error 1010/403 for python urllib), so curl or a browser-like client is required for API access. No SSH remotes to this Forgejo exist locally; local git repos in `C:/Users/Gebruiker/dev` all point at github.com. A second `~/.git-credentials` entry exists for git.atlascorporation.nl (user `chaib`) — see §3.

## 2. GitHub

**Account:** `atlasshb` ("Atlas SHB", type User, created 2025-07-22) — **154 owner repos (11 public, 143 private)**. The sweep itemized 153 of them (all 11 public are present; one private repo is not in the itemized list). **One org:** `Atlas-Corporation-Org` — role `admin`, state `active` (via `gh api user/memberships/orgs/Atlas-Corporation-Org`).

**The "atlascorporation/atlas-corp" entity** from the original question is this org, `Atlas-Corporation-Org`. Related repos exist under other names: personal `atlasshb/atlas-corp` and `atlasshb/Atlas-Corp-Site`, plus org repos `atlascorp-site`, `atlascorp-src` and `atlas-platform`.

### Orgs

| Org | Repos | Role |
|---|---|---|
| `Atlas-Corporation-Org` | 67 (66 private + 1 public: `atlas-arcade`) | admin (active) |

### 2.1 Personal repos — atlasshb (153 itemized of 154)

| Repo | Visibility | Purpose (GitHub description) |
|---|---|---|
| `atlasshb/2DAY` | public | 2DAY Field OS: offline-first day planner and door-coaching PWA for door-to-door and field sales teams |
| `atlasshb/abbassicleaning-site` | private | — |
| `atlasshb/agent-harness` | private | Cost-ordered AI workflow orchestration: thread-centric cards with intelligent escalation across model tiers |
| `atlasshb/atlas-academy` | private | — |
| `atlasshb/atlas-academy-staging` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-academy-staging |
| `atlasshb/atlas-academy-toolkit` | private | Odoo eLearning course-building scripts, components and technique notes for Atlas Academy (private) |
| `atlasshb/atlas-academy-wiki` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-academy.wiki |
| `atlasshb/atlas-agent-config` | private | — |
| `atlasshb/atlas-agent-memory` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-agent-memory |
| `atlasshb/atlas-agent-memory-wiki` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-agent-memory.wiki |
| `atlasshb/atlas-agent-org` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-agent-org |
| `atlasshb/atlas-agents` | private | — |
| `atlasshb/atlas-assistant` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-assistant |
| `atlasshb/atlas-brigade` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-brigade |
| `atlasshb/atlas-caddy` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-caddy |
| `atlasshb/atlas-complies-connector` | private | — |
| `atlasshb/atlas-complies-guard` | private | — |
| `atlasshb/atlas-core` | private | — |
| `atlasshb/atlas-core-loop` | private | Review-gated operator workspace — Task > Evidence > Review > Execute > Audit |
| `atlasshb/atlas-corp` | private | — |
| `atlasshb/atlas-corp-pages` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-corp-pages |
| `atlasshb/Atlas-Corp-Site` | private | Atlas Corp Site |
| `atlasshb/atlas-dev-setup` | private | Cross-device AI context setup with Syncthing, Obsidian, MeshCentral, and multi-AI agent configs |
| `atlasshb/atlas-docs` | private | — |
| `atlasshb/atlas-electron` | private | — |
| `atlasshb/atlas-exact` | private | Atlas Exact Online connector — Odoo 19 module. Direct REST, SalesEntries (Type 20/21), OAuth + token-broker, cent-exact VAT parity |
| `atlasshb/atlas-finance-administratie` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-finance-administratie |
| `atlasshb/atlas-finance-sync` | private | — |
| `atlasshb/atlas-fleet` | private | — |
| `atlasshb/atlas-harness` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-harness |
| `atlasshb/atlas-infra` | private | Atlas mesh: brain, orchestrator, bridge, NATS, Caddy — running on atlas-01 (Hetzner) |
| `atlasshb/atlas-integrations` | private | — |
| `atlasshb/atlas-integrations-wiki` | private | Backup mirror of git.atlascorporation.org/atlas/atlas-integrations.wiki |
| `atlasshb/atlas-invoice-api` | private | — |
| `atlasshb/atlas-invoice-api-server` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-invoice-api-server |
| `atlasshb/atlas-invoice-api-wiki` | private | Backup mirror of git.atlascorporation.org/atlas/atlas-invoice-api.wiki |
| `atlasshb/atlas-kanban` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-kanban |
| `atlasshb/atlas-knowledge` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-knowledge |
| `atlasshb/atlas-mailsync` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-mailsync |
| `atlasshb/atlas-mcp` | public | Atlas MCP — a Model Context Protocol server (Python) exposing tools/context to AI agents |
| `atlasshb/atlas-mcp-private` | private | Atlas MCP — shared Model Context Protocol config + Syncthing-paired with atlasworkspace.eu mesh |
| `atlasshb/atlas-mem` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-mem |
| `atlasshb/atlas-notify` | private | — |
| `atlasshb/atlas-notify-server` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-notify-server |
| `atlasshb/atlas-notify-wiki` | private | Backup mirror of git.atlascorporation.org/atlas/atlas-notify.wiki |
| `atlasshb/atlas-odoo-api-center` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-odoo-api-center |
| `atlasshb/atlas-odoo-bisogno-exact` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-odoo-bisogno-exact |
| `atlasshb/atlas-odoo-bisogno-service` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-odoo-bisogno-service |
| `atlasshb/atlas-odoo-complies-connector` | private | Backup mirror of git.atlascorporation.org/atlas/atlas-odoo-complies-connector |
| `atlasshb/atlas-odoo-complies-connector-wiki` | private | Backup mirror of git.atlascorporation.org/atlas/atlas-odoo-complies-connector.wiki |
| `atlasshb/atlas-odoo-exact-wiki` | private | Backup mirror of git.atlascorporation.org/atlas/atlas-odoo-exact.wiki |
| `atlasshb/atlas-odoo-migration` | private | — |
| `atlasshb/atlas-odoo-migration-server` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-odoo-migration-server |
| `atlasshb/atlas-ops` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-ops |
| `atlasshb/atlas-os` | private | — |
| `atlasshb/atlas-os-programma` | private | Atlas OS programme (private) |
| `atlasshb/atlas-os-public` | public | Atlas OS — self-hosted autonomous AI infrastructure (model routing, fleet, cross-context memory): architecture docs |
| `atlasshb/atlas-os-public-private` | private | Atlas OS: autonomous AI infrastructure — model routing, fleet, MeshCentral, Syncthing, VPS, cross-context AI memory |
| `atlasshb/atlas-os-surfaces` | private | — |
| `atlasshb/atlas-os-wiki` | private | Backup mirror of git.atlascorporation.org/aihub/atlas-os.wiki |
| `atlasshb/atlas-outbound` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-outbound |
| `atlasshb/atlas-pos` | private | — |
| `atlasshb/atlas-pos-public` | public | Atlas POS — open-source research and Odoo 19 + Pin Vandaag card-terminal components (de-identified) |
| `atlasshb/atlas-pos-public-wiki` | private | Backup mirror of git.atlascorporation.org/atlas/atlas-pos-public.wiki |
| `atlasshb/atlas-pos-wiki` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-pos.wiki |
| `atlasshb/atlas-sbhb` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-sbhb |
| `atlasshb/atlas-scripts` | private | — |
| `atlasshb/atlas-secondbrain` | private | — |
| `atlasshb/atlas-secondbrain-server` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-secondbrain-server |
| `atlasshb/atlas-secondbrain-stack` | public | Self-hosted "second brain": FTS5+RRF recall over your own data (Odoo, Nextcloud, Firefly, mail) + a Cerebras Pulse monitoring cockpit. Docker, Caddy, Authentik. Full build docs, no secrets |
| `atlasshb/atlas-secondbrain-wiki` | private | Backup mirror of git.atlascorporation.org/atlas/atlas-secondbrain.wiki |
| `atlasshb/atlas-supplier-guards` | private | — |
| `atlasshb/atlas-swarm` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-swarm |
| `atlasshb/atlas-swarm-mesh` | private | Backup mirror of git.atlascorporation.org/chaib/atlas-swarm-mesh |
| `atlasshb/atlas-system` | private | — |
| `atlasshb/atlas-threads` | private | Backup mirror of git.atlascorporation.org/atlas-admin/atlas-threads |
| `atlasshb/atlas-token-saving` | private | Token-saving fleet configs: codebase-memory-mcp (CBM) installers, opencode template, AGENTS token-discipline rules |
| `atlasshb/atlas-vault` | private | Atlas operational vault — cycles, decisions, runbooks, handoffs for the mesh |
| `atlasshb/atlas-wiki` | private | — |
| `atlasshb/atlas-wiki-private` | private | — |
| `atlasshb/atlas-woo` | private | — |
| `atlasshb/Atlas-Workspace` | public | Atlas Workspace |
| `atlasshb/atlas01-healthz` | private | Backup mirror of git.atlascorporation.org/chaib/atlas01-healthz |
| `atlasshb/atlasacademy-site` | private | Backup mirror of git.atlascorporation.org/chaib/atlasacademy-site |
| `atlasshb/atlasagency-site` | private | Backup mirror of git.atlascorporation.org/chaib/atlasagency-site |
| `atlasshb/atlascorp-site` | private | — |
| `atlasshb/atlascorp-src` | private | — |
| `atlasshb/atlascorporation` | private | Local-first operator shell and context authority above files, tasks, systems, and controlled execution |
| `atlasshb/atlashub-site` | private | Backup mirror of git.atlascorporation.org/chaib/atlashub-site |
| `atlasshb/atlasscribe` | private | Backup mirror of git.atlascorporation.org/chaib/atlasscribe |
| `atlasshb/atlasworks` | private | — |
| `atlasshb/atlasworks-boekhouding` | private | Atlas Works boekhouding — financial records, invoices, client docs |
| `atlasshb/atlasworks-overnight` | private | — |
| `atlasshb/atlasworks-webshop` | private | — |
| `atlasshb/atlasworks-wp-src` | private | — |
| `atlasshb/BarakahConnect` | private | Barakah Connect site mirror (van Alpakash, eigen copy) |
| `atlasshb/bisogno-monitor` | private | Backup mirror of git.atlascorporation.org/chaib/bisogno-monitor |
| `atlasshb/bisogno-status` | private | Backup mirror of git.atlascorporation.org/chaib/bisogno-status |
| `atlasshb/cerebras` | private | — |
| `atlasshb/claude-memory-met` | private | Claude Code memory snapshots from MET-Desktop (boaar profile) — operator-private |
| `atlasshb/clients-bisogno` | private | — |
| `atlasshb/corp-site` | private | Backup mirror of git.atlascorporation.org/chaib/corp-site |
| `atlasshb/factmem` | public | Persistent, correctable memory for AI agents: provenance, confidence, correction-by-supersede, expiry-on-read. Plus what we measured about agent token economics |
| `atlasshb/fisabil-i-allah` | private | — |
| `atlasshb/galaxy-hub` | public | The missing layer over Claude Code's flat session list: local topic clustering, tiles, tree and an Obsidian-style graph over your sessions. Zero dependencies. Community project of AI HUB Tilburg |
| `atlasshb/gh-atlasshb-atlas-secondbrain-stack` | private | — |
| `atlasshb/gh-atlasshb-galaxy-hub` | private | — |
| `atlasshb/gh-dietrichgebert-ponytail` | private | — |
| `atlasshb/gh-egonex-ai-understand-anything` | private | — |
| `atlasshb/gh-enislucas-himmah` | private | — |
| `atlasshb/gh-enislucas-job-hunter` | private | — |
| `atlasshb/gh-enislucas-manara` | private | — |
| `atlasshb/gh-exxeta-exxperts` | private | — |
| `atlasshb/gh-justvugg-colibri` | private | — |
| `atlasshb/gh-mesh-llm-mesh-llm` | private | — |
| `atlasshb/gh-shubhamsaboo-awesome-llm-apps` | private | — |
| `atlasshb/hk-intercare` | private | — |
| `atlasshb/ideomachy` | public | A Dutch-language debate arena where the policy map, not the thread, is the object of debate. Self-hosted Discourse + n8n + an AI jury |
| `atlasshb/ideomachy-wiki` | private | Backup mirror of git.atlascorporation.org/chaib/ideomachy.wiki |
| `atlasshb/lesson-capture` | private | Backup mirror of git.atlascorporation.org/chaib/lesson-capture |
| `atlasshb/lightflow` | public | — |
| `atlasshb/LocalCoinSwap-Prototype` | public | Local, refresh-proof profile-name override for a LocalCoinSwap profile page — a demo/prototype tool (changes only your own browser view) |
| `atlasshb/met-drive-backup` | private | READ-ONLY static GET-only mirror/record of the MET site. NOT a restorable backup. Private |
| `atlasshb/met-identity-brigade` | private | MET Tilburg identity & onboarding brigade: SSO-first, MFA, one-time enrollment/reset links, no plaintext secrets — research + runbook |
| `atlasshb/met-my-backup` | private | READ-ONLY static GET-only mirror of public pages of my.metilburg.nl (Odoo). NOT a restorable backup. Private |
| `atlasshb/met-node2` | private | — |
| `atlasshb/met-tilburg` | private | — |
| `atlasshb/met-website` | private | MET Tilburg website: homepage concepts and redesign (Ghaith). Source of truth for /home1-3 served via Caddy on atlas-01 |
| `atlasshb/met-wordpress-backup` | private | READ-ONLY static GET-only mirror/record of the MET site. NOT a restorable backup. Private |
| `atlasshb/metilburg` | private | metilburg.nl — Moslim Empowerment Tilburg. WordPress theme (met-empowerment), custom code, rebuild & dev workflow |
| `atlasshb/nalatenschap` | private | — |
| `atlasshb/obsidian-ai-mindmeld` | private | — |
| `atlasshb/Odoo` | private | Mirror of KoffieBisogno/Odoo for Atlas SHB |
| `atlasshb/oss-analytics-stack` | private | — |
| `atlasshb/override` | private | — |
| `atlasshb/personal-os` | private | Personal OS — Atlas personal life & finance stack: composition of Firefly III, Vikunja, Homepage, Nextcloud, Paperless, Odoo bridge, ntfy, Authentik + MCP |
| `atlasshb/pinvandaag-console` | private | Pin Vandaag Partner Console (Odoo 19 addon) — workspace for dashboard phases 1-2; canonical copy in Atlas-Corporation-Org/atlas-platform |
| `atlasshb/plexus` | private | Backup mirror of git.atlascorporation.org/atlas/plexus |
| `atlasshb/plexus-wiki` | private | Backup mirror of git.atlascorporation.org/atlas/plexus.wiki |
| `atlasshb/pos-clients` | private | — |
| `atlasshb/secondbrain` | private | — |
| `atlasshb/secondbrain-wiki` | private | Backup mirror of git.atlascorporation.org/aihub/secondbrain.wiki |
| `atlasshb/session-atlas` | private | — |
| `atlasshb/tilburg-hub` | private | — |
| `atlasshb/vault-automation` | private | — |
| `atlasshb/work-atlas-pos-public` | private | Backup mirror of git.atlascorporation.org/chaib/work-atlas-pos-public |
| `atlasshb/work-nebula-e2e-test` | private | Backup mirror of git.atlascorporation.org/chaib/work-nebula-e2e-test |
| `atlasshb/work-pubrepo` | private | Backup mirror of git.atlascorporation.org/chaib/work-pubrepo |
| `atlasshb/work-swarm-aider-test-20261001` | private | Backup mirror of git.atlascorporation.org/chaib/work-swarm-aider-test-20261001 |
| `atlasshb/work-swarm-aider-verify-20261001` | private | Backup mirror of git.atlascorporation.org/chaib/work-swarm-aider-verify-20261001 |
| `atlasshb/work-swarm-crush-test-20261001` | private | Backup mirror of git.atlascorporation.org/chaib/work-swarm-crush-test-20261001 |
| `atlasshb/work-swarm-qwen-test-20261001` | private | Backup mirror of git.atlascorporation.org/chaib/work-swarm-qwen-test-20261001 |
| `atlasshb/work-swarm-smol-test-20261001` | private | Backup mirror of git.atlascorporation.org/chaib/work-swarm-smol-test-20261001 |

GitHub last-update dates were not captured in this sweep. Purposes are the GitHub descriptions verbatim; "—" = no description set.

### 2.2 Org repos — Atlas-Corporation-Org (67)

| Repo | Visibility | Purpose (GitHub description) |
|---|---|---|
| `Atlas-Corporation-Org/atlas-platform` | private | Atlas Corporation platform — Odoo stack (atlas-01), corporate site (atlascorporation.org) and My portaal (my.atlascorporation.org): config, custom addons, site view exports |
| `Atlas-Corporation-Org/company-governance` | private | Atlas company charter and agent briefs |
| `Atlas-Corporation-Org/.github` | private | Atlas Corporation - public org profile |
| `Atlas-Corporation-Org/addons-awstg` | private | Atlas Works staging Odoo addons |
| `Atlas-Corporation-Org/atlas-agent-stack` | private | agent-company runtime: mem0, litellm, mcp, connect kit |
| `Atlas-Corporation-Org/atlas-academy` | private | Atlas Academy — online leerplatform voor ondernemers. Odoo 19 eLearning + Caddy fusion. 9 cursussen, 153 quizvragen, één domein |
| `Atlas-Corporation-Org/atlas-agent-memory` | private | Atlas Corporation agent memory - persistent state for autonomous AI operations |
| `Atlas-Corporation-Org/atlas-agent-org` | private | Atlas agent organisation: department threads (managers + employees), master orchestrator prompt, launch scripts, Odoo task bridge, swarm journal + memory consolidation. The swarms operating manual |
| `Atlas-Corporation-Org/atlas-agents` | private | Atlas agent swarm - distributed AI compute cluster |
| `Atlas-Corporation-Org/atlas-assistant` | private | Atlas mail pipeline: server-side Sieve triage, digest, and Odoo/ntfy actions |
| `Atlas-Corporation-Org/atlas-authentik-library` | private | Authentik library cleanup 2026-09-23 |
| `Atlas-Corporation-Org/atlas-brain` | private | atlas-01:/opt/atlas/brain (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlas-brigade` | private | Atlas Brigade: gated, propose-only agent runner for running a small company |
| `Atlas-Corporation-Org/atlas-caddy` | private | Atlas internal - atlas-caddy |
| `Atlas-Corporation-Org/atlas-corp-pages` | private | atlas-01:/opt/atlas/corp-pages (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlas-docs` | private | Atlas Corporation documentation hub - AI-first operations knowledge base |
| `Atlas-Corporation-Org/atlas-electron` | private | Atlas OS unified Electron shell |
| `Atlas-Corporation-Org/atlas-exact` | private | Atlas Exact Online connector (Odoo 19 module) — direct REST, OAuth/broker, SalesEntries |
| `Atlas-Corporation-Org/atlas-finance-administratie` | private | Finance administratie + gemeente Tilburg inkomstenverklaringen (PRIVATE) |
| `Atlas-Corporation-Org/atlas-finance-sync` | private | Deterministic KOR bookkeeping bot: Odoo -> Excel + Cerebras tile + secondbrain digest |
| `Atlas-Corporation-Org/atlas-fleet` | private | Atlas Corporation fleet orchestration - managed infrastructure for AI operations |
| `Atlas-Corporation-Org/atlas-harness` | private | Atlas swarm harness (cards/ladder/evaluators) - operator handoff docs and orientation. Engine lives at /opt/atlas/harness on atlas-01 |
| `Atlas-Corporation-Org/atlas-infra-config` | private | atlas-01:/opt/atlas/infra-config (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlas-invoice-api-server` | private | Private home for atlas-01 server branches of atlas/atlas-invoice-api |
| `Atlas-Corporation-Org/atlas-kanban` | private | atlas-01:/opt/atlas/repos/atlas-kanban (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlas-knowledge` | private | Atlas Corporation knowledge base - structured second brain for AI-first operations |
| `Atlas-Corporation-Org/atlas-mailsync` | private | atlas-01:/opt/atlas/mailsync (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlas-mem` | private | Cross-host persistent fact memory for agents |
| `Atlas-Corporation-Org/atlas-notify-server` | private | Private home for atlas-01 server branches (moved out of a public repo 2026-09-13) |
| `Atlas-Corporation-Org/atlas-odoo-api-center` | private | atlas-01:/opt/atlas-odoo/addons/atlas_api_center (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlas-odoo-bridge` | private | Atlas internal - atlas-odoo-bridge |
| `Atlas-Corporation-Org/atlas-odoo-compose` | private | Atlas Odoo 19 compose (prod instance :8069) |
| `Atlas-Corporation-Org/atlas-odoo-migration` | private | Odoo SaaS Enterprise → Community migration scripts 2026 |
| `Atlas-Corporation-Org/atlas-odoo-migration-server` | private | Private home for atlas-01 server branches (moved out of a public repo 2026-09-13) |
| `Atlas-Corporation-Org/atlas-ops` | private | Atlas internal - atlas-ops |
| `Atlas-Corporation-Org/atlas-os-surfaces` | private | Atlas internal - atlas-os-surfaces |
| `Atlas-Corporation-Org/atlas-outbound` | private | atlas-01:/opt/atlas/outbound (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlas-pos` | private | Atlas POS-Ops fleet + Atlas Works productization stack |
| `Atlas-Corporation-Org/atlas-reach` | private | Atlas Reach 3D spatial command center |
| `Atlas-Corporation-Org/atlas-sbhb` | private | Second brain home base — Atlas OS pipeline + council docs |
| `Atlas-Corporation-Org/atlas-scripts` | private | Atlas internal - atlas-scripts |
| `Atlas-Corporation-Org/atlas-secondbrain-server` | private | Private home for atlas-01 server branches (moved out of a public repo 2026-09-13) |
| `Atlas-Corporation-Org/atlas-swarm` | private | Atlas Corporation swarm - multi-agent orchestration for AI-first operations |
| `Atlas-Corporation-Org/atlas-swarm-mesh` | private | ATLAS swarm mesh: inter-agent protocol, task bus, handoffs |
| `Atlas-Corporation-Org/atlas-vault` | private | Atlas Corporation canonical vault — strategies, roadmaps, events, state |
| `Atlas-Corporation-Org/atlas-wiki-private` | private | Atlas Corporation private vault — operator-only |
| `Atlas-Corporation-Org/atlas-woo` | private | Atlas internal - atlas-woo |
| `Atlas-Corporation-Org/atlas01-healthz` | private | atlas-01 server state (private; created by atlas-git-snapshot) |
| `Atlas-Corporation-Org/atlasacademy-site` | private | Atlas Academy public static site (leerplatform, esf, bisl, academy pages) |
| `Atlas-Corporation-Org/atlasagency-site` | private | atlas-01:/opt/atlas/agency-wordpress/html (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlascorp-site` | private | atlascorporation.nl atlascorp-site (auto-baselined 2026-07-10) |
| `Atlas-Corporation-Org/atlascorp-src` | private | atlascorporation.nl atlascorp-src (auto-baselined 2026-07-10) |
| `Atlas-Corporation-Org/atlashub-site` | private | atlas-01:/var/www/atlashub.nl (server repo, created 2026-09-13) |
| `Atlas-Corporation-Org/atlasscribe` | private | AtlasScribe meeting transcription tool (from nebula PC) |
| `Atlas-Corporation-Org/atlasworks` | private | AtlasWorks WooCommerce site source + rebuilds + market-websites |
| `Atlas-Corporation-Org/atlasworks-wp-src` | private | atlasworks.nl WP child theme + mu-plugins (live source, versioned from 2026-07-07 funnel sprint) |
| `Atlas-Corporation-Org/cerebras` | private | Cerebras - Atlas ops cockpit (Phase 0: Pulse + gated self-heal) |
| `Atlas-Corporation-Org/corp-site` | private | Atlas internal - corp-site |
| `Atlas-Corporation-Org/factmem` | private | Generalized public-ready extract: persistent correctable agent memory + token economics |
| `Atlas-Corporation-Org/ideomachy` | private | Ideomachy - self-hosted AI-moderated debate arena (Discourse + n8n + LLM). Includes the reverse-proxy real-client-IP fix for Discourse signup/spam rate limiting |
| `Atlas-Corporation-Org/lesson-capture` | private | Local lesson/course audio capture (WASAPI loopback) + live monitor — pairs with Whishper for transcription |
| `Atlas-Corporation-Org/nalatenschap` | private | Atlas Digital Succession System — crisismandaat, architecture, scripts (geen secrets) |
| `Atlas-Corporation-Org/OVERRIDE` | private | Anti-snooze wake protocol — Jabra routing, aqeedah questions, game warden, session coach |
| `Atlas-Corporation-Org/zcode-memory` | private | ZCode memory snapshot - sync across PC/met/Nebula (swarm 2026-10-14) |
| `Atlas-Corporation-Org/atlas-arcade` | public | Self-hosted Gather/Habbo-style conference & game hub - WorkAdventure + OpenFront + Luanti + Mumble behind one domain |
| `Atlas-Corporation-Org/portaal-prototype` | private | Klantportaal-prototype (Node/Express demo) van Ghaith — 15 okt 2026 |
| `Atlas-Corporation-Org/my.metilburg` | private | MET Tilburg: my.metilburg.nl website (Odoo) - homepage concepten en redesign |

GitHub last-update dates were not captured in this sweep.

**Access (GitHub).** The `gh` CLI itself is unauthenticated (`gh auth status` → "You are not logged into any GitHub hosts"; no hosts.yml). Two working paths: (1) SSH — `~/.ssh/config` lines 1-6 define `Host github-atlas -> github.com` with `IdentityFile C:/Users/Gebruiker/.ssh/id_ed25519_zcode` (IdentitiesOnly); `ssh -T` with that key returned "Hi atlasshb!". (2) REST — `gh` was invoked with `GH_TOKEN` read from `~/.git-credentials` (classic PAT for atlasshb, value never printed); `gh api -i user` showed scopes `gist, repo, workflow`.

**Mirror pattern.** 59 of the 153 itemized personal repos are labeled "Backup mirror of git.atlascorporation.org/…" — GitHub is a backup tier for the self-hosted Forgejo, which `gh` cannot inventory (canonical remote owners there: `atlas` / `atlas-admin` / `chaib` / `aihub`). Suffix conventions: `-wiki` = mirror of a Forgejo repo's wiki; `-server` = atlas-01 server branches moved out of public repos (2026-09-13); `gh-*` = third-party GitHub mirrors; `work-swarm-*` = agent test workspaces (2026-10-01). Not everything is mirrored: `chaib/atlas-work` is marked "never mirror", and `atlas-scripts` / `atlas-os-surfaces` are held out of GitHub on gitleaks findings (up to 8 credentials across 3 commits pending rotate-and-purge).

## 3. git.atlascorporation.nl — dead shell, no git server

Checked in this sweep:

- Both `https://` and `http://` return **200 with 0-byte bodies**: `curl -sk "https://git.atlascorporation.nl/" | wc -c` → `0`
- `Server: cloudflare`; **no `Location` redirect** on any path
- DNS resolves to Cloudflare proxy IPs: `104.21.88.247` / `172.67.154.176`
- `api/v1/repos/search?limit=5` returns an **empty 200** instead of Forgejo's `{"ok":true,"data":[...]}` JSON

**Conclusion: git.atlascorporation.nl is not a Forgejo (or any) git server — it is an empty Cloudflare-proxied shell.** The domain resolves and answers 200 on both http and https, but serves zero-byte bodies on every path including the API, with no redirect target — meaning no application is hosted behind it. (A stale `~/.git-credentials` entry for this host, user `chaib`, still exists.)

## 4. Convention

- **What lives where.** Canonical development remote: the self-hosted Forgejo at `git.atlascorporation.org` (owners `atlas`, `atlas-admin`, `chaib`, `aihub`, `aihub-archive`). Off-site/company tier on GitHub: `atlasshb` personal (backup mirrors + standalone projects + client work) and `Atlas-Corporation-Org` (company platform: Odoo stack on atlas-01, corporate site atlascorporation.org, My portaal, governance, agent stack).
- **Server repos.** A family of repos are versioned snapshots of live paths on atlas-01 (`/opt/atlas/...`), mostly created 2026-09-13: `atlas-mailsync`, `atlas-infra-config`, `atlas-brain`, `atlas-kanban`, `atlas-outbound`, `atlas-corp-pages`, `atlas-odoo-api-center`, `atlas01-healthz`, … Note: per the atlas-ops doc card (status 2026-11-14), atlas-01 has been decommissioned — these repos are now reference copies.
- **Mirror hygiene.** `chaib/atlas-work` = client automation workspaces, "never mirror". `atlasshb/met-drive-backup`, `met-my-backup`, `met-wordpress-backup` are read-only static records, explicitly NOT restorable backups. `atlas-scripts` and `atlas-os-surfaces` stay off GitHub pending credential rotate-and-purge (gitleaks findings).
- **Local checkouts.** Under `C:/Users/Gebruiker/dev` (11 entries: atlas-stack, maestro, night-shift, odoo19-docs, …). All local git repos there point at github.com remotes; no local SSH remotes to the Forgejo exist.
- **Docs rule.** Every repo gets a README. The 2026-11-13 rebuild doc lands in the ops repo.
