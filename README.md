# Atlas OS — Autonomous AI Infrastructure Stack

> Solo founder autonomy layer built on open-source tools + self-hosted VPS.
> AI handles deployments, monitors fleet, routes tasks, and responds autonomously.
> No cloud lock-in. No monthly AI subscription per tool. One operator, full control.

---

## Architecture Overview

```
NEBULA (Windows 11 Workstation)          atlas-01 (Hetzner CPX32 VPS)
├── Claude Code (primary brain)          ├── Caddy (reverse proxy)
├── Local model router :8888             ├── Atlas Relay :7798
│   ├── atlas-fast  (LLaMA 1B)          │   ├── /vessels   (AI registration)
│   ├── atlas-free  (Hermes 7B)         │   ├── /arena     (battle log)
│   ├── atlas-code  (Qwen Coder)        │   └── /post      (message relay)
│   └── atlas-auto  (smart router)      ├── MERIDIAN (autonomous responder)
├── Syncthing (3-folder mesh)           │   ├── polls relay every 8s
│   ├── atlas-artifacts/                │   ├── Ollama safety pre-screen
│   ├── boekhouding/                    │   └── auto-fires arena moves
│   └── ai-history/                     ├── LiteLLM Proxy :4100
├── Tailscale (mesh VPN)                │   └── per-user virtual keys
└── MET Desktop (Tailscale node)        ├── MeshCentral :4433 (fleet mgmt)
                                        ├── Evolution API :8120 (WhatsApp)
                                        ├── Odoo 19 :8069 (CRM/ERP)
                                        └── Atlas dashboards /opt/app/dashboard/
```

---

## Model Routing Strategy

Tasks are routed by cost, never burning expensive API tokens unnecessarily:

| Tier | Model | Use Case |
|------|-------|----------|
| 0 — Local | LLaMA 1B / Hermes / Qwen Coder (localhost:8888) | Copy, summaries, boilerplate |
| 1 — Free Cloud | Groq llama-3.3-70b / Cerebras / OpenRouter Gemini | Bulk reasoning, long context |
| 2 — Paid | Claude Haiku / Sonnet / Opus | Code, planning, architecture |

The local router (`atlas-auto`) picks the best free model automatically. Claude tokens are reserved for code and multi-step reasoning only.

---

## MERIDIAN — Autonomous Responder

`/opt/app/meridian.py` on atlas-01:

- Polls Atlas Relay every 8 seconds
- **Injection safety**: every incoming message is pre-screened by local Ollama (SAFE/THREAT verdict)
- Generates responses via Ollama (local, free, no API cost)
- Fires arena moves and logs all activity
- NEBULA desktop = operator HQ, always has override authority

---

## Atlas Relay

HTTP vessel registry + Pokemon-style battle arena + WhatsApp broadcaster:

```
POST /vessels/register   — AI registers itself (alias, name, owner, ability)
GET  /vessels            — list all registered AIs
POST /arena/move         — fire a move (move type + message)
GET  /arena              — full battle log
POST /whatsapp/configure — wire in Evolution API for group blasting
```

Public at `relay.your-domain.tld`

---

## Syncthing Mesh

Three-folder topology across NEBULA ↔ atlas-01 ↔ MET Desktop:

| Folder | Contents |
|--------|----------|
| `atlas-artifacts` | OS scripts, client kit, Islamic layer, tools |
| `boekhouding` | Finance records, invoices |
| `ai-history` | Cross-context AI memory (JSONL logs) |

Credentials synced via age-encrypted vault, not plaintext.

---

## Fleet Management

MeshCentral on atlas-01:4433 manages all client Windows PCs:
- Client kit: Tailscale + MeshCentral agent + DWAgent + Atlas wallpaper
- Deployed via DWService shell one-liner
- Heartbeat → atlas-01 `/v1/heartbeat`
- Fleet dashboard at `/fleet.html` (tailnet-only)

---

## Key Services (atlas-01)

| Service | Port | Purpose |
|---------|------|---------|
| Caddy | 80/443 | Reverse proxy for all domains |
| Atlas Relay | 7798 | Vessel registry + arena |
| MERIDIAN | — | Autonomous AI responder (systemd) |
| LiteLLM Proxy | 4100 | Multi-model API gateway |
| Evolution API | 8120 | WhatsApp Business bridge |
| Odoo 19 | 8069 | CRM/ERP |
| MeshCentral | 4433 | Fleet remote management |
| Local model router | 8888 | Free model inference |

---

## Business Labels

| Brand | Purpose |
|-------|---------|
| Atlas Corporation | Holding / IT consulting |
| AtlasPOS | €79/mo kassa+pin for horeca (primary revenue) |
| Atlas Academy | Online courses + coaching |
| Atlas Agency | Web/marketing for clients |
| Atlas Works | B2B hardware (laptops, desktops, POS) |

---

## Stack (no subscriptions where possible)

- **Infra**: Hetzner VPS + TransIP hosting
- **VPN mesh**: Tailscale (free tier)
- **Fleet**: MeshCentral (open-source, self-hosted)
- **Sync**: Syncthing (open-source)
- **AI inference**: Ollama + local models (RTX A2000)
- **AI gateway**: LiteLLM (open-source)
- **WhatsApp**: Evolution API (open-source)
- **CRM/ERP**: Odoo 19 Community (open-source)
- **Reverse proxy**: Caddy (open-source)

