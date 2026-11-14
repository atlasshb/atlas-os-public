# The Nebula rebuild — 2026-11-13

**Executive summary**

1. Locked out of authentik's only live admin on 11-13; fixed same morning — root cause was a stale KeePass password plus a dead TOTP stage crashing the flow (`KeyError: totp_device`); the flow is now password-only single-admin with 14-day persistent sessions (`/authentik/root/settings.py:245` in-container patch).
2. KeePassXC is the one vault (~276 entries): browser sweep 56, Vaultwarden 118, Proton 56; the `Alh!` scheme rotated Odoo atlas + abedfood (was `admin123` on a public site).
3. Thin clients went local-first: caddy on `127.0.0.2:443` serves 16 atlas hosts at 5–90ms with no Cloudflare round-trip; 4 of 6 own-login apps already ride authentik SSO.
4. atlas-01 (Hetzner) is dead — the ~56-container stack lives in nebula WSL `/srv/atlas/stacks/<name>`; startup dials to the dead host removed, brain port moved 8765→8766.
5. Open: ~18 external-site password rotations, chatwoot+stalwart SSO providers, authentik session-patch re-apply on every image update, `ext-backup` purge after a week.

---

## 1. Authentik: from lockout to passwordless SSO

`auth.atlascorporation.org` is the master key: `atlasshb` (chaibaarab98@gmail.com, no MFA) gates mesh, wiki (BookStack OIDC), uptime, shop, antepten, desktop, cloud. On 2026-11-13 the operator was locked out of the only live admin (`akadmin`/`chaib` deactivated) — fixed same morning. (MIGRATION-LOG.md:802; memory/authentik-nebula-access-map.md:11-13)

Root cause was a triple:
1. Stale KeePass password — a 15:45 session reset it, value unrecorded.
2. Legacy TOTP stage binding in `default-authentication-flow` crashed `KeyError: totp_device` (`authenticator_totp/stage.py:54`) because the device was already deleted — the flow died mid-stage.
3. Broken `re-evaluate` marker on the `mfa-validation` binding.

Fix (operator-approved MFA removal): deleted TOTP device pk15, TOTP binding (order 31) and `mfa-validation` binding (order 30) — deliberately single-admin, password-only. New random password set via `docker exec -i atlas-authentik-server ak shell`, stored as KeePass `Atlas/Authentik SSO - atlasshb` v3 (plaintext kept out of repo docs). Flow now identification → password → login; verified via the public flow executor (`xak-flow-redirect` after password); stack restarted once for cache flush; `akfix` tasks removed, scripts scrubbed. Trap: `ak shell` parses piped input line-by-line — single-line statements only, `for`/`if` blocks throw SyntaxError.

Persistent sessions: the `SESSION_EXPIRE_AT_BROWSER_CLOSE` env var did NOT work — `/authentik/root/settings.py:245` patched to `False` in-container. **Re-apply on every authentik image update** (rollback = re-run the patch). Edge `EdgeProfile` set `restore_on_startup=1`, so 14-day sessions survive close; `taskkill /F` on Edge loses the cookie, a normal close keeps it. (MIGRATION-LOG.md:848,855)

Synthetic-login seeding recipe (~12 turns learned): authentik's Lit components swallow `typeText`/`setValue` during hydration — click the field, then clipboard Ctrl+V (`Set-Clipboard` from KeePass; `printf %s | clip.exe` silently fails in Git Bash); dismiss save-password popups (MIGRATION-LOG.md:848).

Ops traps: post-reboot host port 28095 (docker-proxy) can time out while containers are healthy — test from inside WSL or the public edge; the stack `.env` bootstrap token is DEAD.

Pending: BookStack first SSO login + claim/replace built-in `admin@admin.com`; `mail.atlascorporation.org` web UI times out (Stalwart webmail not publicly routed; SMTP/IMAP unaffected).

## 2. One vault: KeePass consolidation and the Alh! password scheme

KeePassXC is the single password manager since 2026-11-13. Vault: `C:/Users/Gebruiker/.vault/AtlasVault.kdbx`; passphrase in `.vault/MASTER-KEY.txt` line 3, never printed.

**Browser sweep (11:4x)** — 56 saved passwords (Chrome/Default 32, Edge/Default 24) DPAPI-decrypted in-session into `Browsers/<browser>-<profile>`; extractor `C:/Users/Gebruiker/tmp/browser_pw_extract.py`, plaintext scrubbed (`MIGRATION-LOG.md:833`).

**Vaultwarden (12:0x)** — self-hosted `vault.atlascorporation.org` (137 ciphers: 117 org + 15 atlas-ops@ + 5 chaib@) stayed LOCKED while candidates + ~650 variants failed offline; reset = data loss, not done. Cause: hand-rolled PBKDF2 checks give false negatives — the real master unlocked first try via `bw` CLI, so the CLI is authoritative. Migrated: 5 personal + 117 org (orgid `2cc8fb85`) JSON → `Vaultwarden/root` + `Vaultwarden/Org/<collection>` = 118 logins (dup titles suffixed); `bw` locked + logged out, exports scrubbed; master stored as `Atlas/Vaultwarden - chaib@atlascorporation.nl` (`MIGRATION-LOG.md:833,841`).

**Proton Pass (12:1x)** — operator's Personal CSV export (75 rows) → `Proton/Personal` via `C:/Users/Gebruiker/tmp/proton-csv-import.py`: 56 new, 19 title-dups skipped vs browser/VW imports; aliases + TOTP fields carried as notes; CSV scrubbed from Downloads (`MIGRATION-LOG.md:842`).

**Size** — ~218 entries after VW (`Atlas/` 12 + `Browsers/` 88 incl. both 'Login Data' and 'Login Data For Account' + `Vaultwarden/` 118), ~276 after Proton. Earlier '~470' is unsupported (recorded check: `grep -in 470` over the memory dir → 0 hits) (`MIGRATION-LOG.md:841-842`).

**Browser extensions (12:4x)** — Proton Pass, Bitwarden (was on bitwarden.com CLOUD, not the self-hosted vault), iCloud Passwords removed from Chrome Default; dirs parked `C:/Users/Gebruiker/tmp/ext-backup`, purge after ~1 week. 2026-11-14: `keepassxc.ini` set `QuickUnlock=true` + `LockDatabaseIdleSeconds=86400` — vault open all day, Hello tap after reboot (an earlier note listed Quick Unlock as pending; the 11-14 change supersedes it). Pending: KeePassXC-Browser autofill (`MIGRATION-LOG.md:844`; `memory/keepass-vault-on-nebula.md:13`).

**Alh! scheme (12:3x)** — operator-approved `Alh!<Site>26!` (`Alh!Odoo26!`, `Alh!Mollie26!`), memorable, unique per site; checklist entry `Atlas/Rotation/Password scheme & checklist`. Rotated: Odoo atlas chaib uid2 → `Alh!Odoo26!` verified by real JSON-RPC auth (new accepted, old rejected; `res.users.password` ORM reads return False); abedfood Odoo admin → `Alh!Abedfood26!` (was `admin123` on a public site — critical fix); authentik atlasshb → random pw (`Atlas/Authentik SSO - atlasshb` v3). Stale entries fixed: mesh/cloud atlasshb carry the live authentik pw; `vault.atlascorporation.org` carries the VW master (briefly clobbered, restored + verified); `odoo.atlascorporation.nl` updated (`MIGRATION-LOG.md:843`; `memory/password-scheme-alh.md`).

**Open** — ~18 external sites still on `Ovv-bolocos11!`/`Guercif77!`/`Alhamdoulilah1!` pending per-site browser rotation (vimexx, hnvi, mdl-itmg, pinportal, troostwijk×2, ns.nl, facebook, odoo.com, mollie, maxicom, exact, dwservice, myparcel, freelance, ibc); needs operator for captchas/2FA (`memory/password-scheme-alh.md`). See *Still open*.

**Traps** — `keepassxc-cli add` can't create group paths (`mkdir` per level); duplicate titles need counter suffix or full-group-path addressing; vaultwarden prelogin 403s without a browser User-Agent; clipboard handoff via `powershell Set-Clipboard`, `clip.exe` silently fails. Rollback: only `ext-backup` above; VW master reset rejected as data loss.

## 3. Local-first thin clients: the 127.0.0.2 edge

### Why
Every thin-client page load used to round-trip through Cloudflare. The operator-approved `edge-local-first` verdict (workflow dwfrun-be51e6fe) serves atlas domains on loopback instead: local traffic never leaves the machine, and ledger-verified loads dropped to 5–90ms (`C:/Users/Gebruiker/atlas-server-plan/MIGRATION-LOG.md:855`).

### Architecture
`C:/atlas/caddy/atlasedge/` runs caddy 2.11.9+cloudflare bound to **127.0.0.2:443** (Windows loopback /8 trick), wildcard `*.atlascorporation.org` DNS-01 cert (`CF_API_TOKEN` in `run.cmd`, same token as WSL `dns-cf.env`), proxying plain HTTP to the WSL caddy `127.0.0.1:28080` (`Caddyfile:19`). Traps encoded: `reverse_proxy` to a TLS origin needs per-host SNI — hence HTTP 28080 + Host-header routing; Windows reserves port 80 via HTTP.SYS — hence `auto_https disable_redirects` (`Caddyfile:11`); admin on `127.0.0.2:2019` (`Caddyfile:10`). **Never stop the metilburg caddy** — it owns `127.0.0.1:443`+80 for client pages.

### Launcher
`AppData/Local/AtlasApps/open-all.cmd` opens Edge `--app` windows with `--host-resolver-rules` mapping 16 atlas hosts → 127.0.0.2: per-window DNS, no hosts file, no admin. `open-all-cloud.cmd` = Cloudflare fallback. Autostart is `Startup/atlasedge.vbs` — schtasks registration hit the elevated-ownership trap (access denied). Note: the `Caddyfile:6` header still documents hosts-file pins; that mechanism is history — resolver rules shipped, `hosts.bak` staged unused.

### Persistent SSO
`atlasshb` (no MFA, per operator decision 2026-11-13) at `auth.atlascorporation.org` gates mesh, wiki, uptime, shop, antepten, desktop, cloud. Session persistence, the `settings.py:245` patch and the seeding recipe are in chapter 1; with `restore_on_startup=1` the boot test below logged into every authentik-gated window with zero typing.

### SSO migration — in flight (dwfrun-ff1ad64d)
4 of 6 own-login apps need no new provider: forgejo (OIDC provider id=4 exists), vaultwarden (`SSO_ENABLED=true` verified live), uptime-kuma + docuseal (existing caddy `forward_auth` outpost). **chatwoot + stalwart still need new authentik providers** — create via `ak shell` at the main-agent gate (flash agents lack an API token).

### Verification & rollback
Ledger checks (`MIGRATION-LOG.md:855` — run in the original session, not re-run here): 10 hosts returned 200/301/302 with valid certs at 5–90ms; a boot test logged into every authentik-gated window with zero typing. Rollback: restore `open-all.cmd.bak-20261113-localfirst`; `hosts.bak` staged per log:855 but never deployed — and see the rollback map in chapter 5: that backup pair was **not found on disk** at verification time. Closing Edge fully is now safe.

## 4. De-atlas-01: Hetzner retirement, startup diet and memory cleanup

### Hetzner outphased
atlas-01 (`195.201.25.64` / `100.93.16.81`) is dead since ~2026-11-09; the ~56-container stack runs on nebula WSL Ubuntu-22.04 under `/srv/atlas/stacks/<name>`. Directive written to the `MEMORY.md` banner, 4 memory files and `atlas-server-plan/HETZNER-STATUS.md` — never SSH atlas-01 (`MIGRATION-LOG.md:858`; `memory/atlas-01-dead-nebula-hosts-stack.md`). WHY: any recovery path that dials a dead host never fires.

### Startup diet (21:0x)
Two atlas-01 dials, found by grepping Startup script *contents* (invisible in the registry), disabled — backups in `.zcode/backup/startup-dietician-20261113/` (`MIGRATION-LOG.md:865`):
- Task `\atlas-brain-tunnel` (`ssh -N -L 8790 → atlas-01`) disabled via elevated `schtasks` (user-level disable = access denied), State Disabled, not deleted. Rollback: re-enable.
- `ssh -L 4100` line in `atlas-gate-startup.cmd` commented out (`.bak-20261113`); atlas-hud node line kept. Rollback: restore `.bak`.

### Brain port drift
`atlas-brain` 8765→8766 — Windows Docker Desktop `dialooglab-web` shadowed `127.0.0.1:8765` via mirrored loopback. One-line compose sed; `.claude.json` url restored from `.zcode/backup/claude.json.bak-20261113-brainport`; MCP initialize on 8766 verified HTTP 200 (`MIGRATION-LOG.md:859`). Knowledge-auditor flagged dead retrieval paths (`atlas_context_search` → atlas-01 ssh timeout, `agent_memory.db` stale 2026-08-16, BookStack token 401) and stale topic `agent-brain-nebula` still saying 8765 (`MIGRATION-LOG.md:867`).

### OpenCode: nothing on the day
`grep -in opencode MIGRATION-LOG.md` → 7 hits, all 11-09..11-12 (lines 289–793; autostart already disabled 11-10, line 492); `grep -rin opencode` over the memory dir → 0 hits (both re-run 2026-11-14). Nearest 11-13 item is OpenBot: npm `openbot` (meetopenbot/openbot, MIT) at `C:/Users/Gebruiker/atlas-ai/openbot` (164 pkgs, 291MB), wired to LiteLLM `OPENAI_BASE_URL=127.0.0.1:4101/v1`, port 3220 PID 23168 (LAN-visible `0.0.0.0`), plugin downgraded 1.11.2→0.1.11 for the factory-shape loader, round-trip `WIRE-OK-3220` via `/api/publish` (`MIGRATION-LOG.md:838`).

### Browser extensions (12:4x)
Proton Pass, Bitwarden (bitwarden.com cloud) and iCloud Passwords removed from Chrome Default; parked at `C:/Users/Gebruiker/tmp/ext-backup`, purge after ~1 week — full detail and KeePassXC follow-ups in chapter 2 (only KeePassXC-Browser autofill still pending; Quick Unlock live since 2026-11-14) (`MIGRATION-LOG.md:844`).

### Memory cleanup
Chat-history index built: FTS5 over past sessions (1685 zcode + 416 claude-code + 20 codex) via `python C:/Users/Gebruiker/AI/chat-history/search.py`; `.md` exports redact secrets as `<PW sha=...>`; unredacted originals stay in `.claude/projects` jsonl + `~/.zcode/cli/db/db.sqlite` (`memory/chat-history-index.md`).

## 5. Operational traps and rollback map

Source: `C:/Users/Gebruiker/atlas-server-plan/MIGRATION-LOG.md` — 48 entries for 2026-11-13, lines 795–869 (`grep -n "^- 2026-11-13"`; cited lines 802/833/841–844/848/855/858/859/865 spot-checked by the collector that authored this map — not re-run by the editor). Per-domain traps live in their chapters: authentik + login seeding in ch. 1, KeePass/Vaultwarden CLI in ch. 2, caddy/edge in ch. 3. Unique here:

**Tooling.** Never drive the operator's live Chrome via computer-use; declare workflow preset artifacts before any `report(item, '<id>')` call.

**Rollback map** (paths `ls`-verified by the collector; not re-verified by the editor):
- `\atlas-brain-tunnel` schtasks disabled, not deleted → import `C:/Users/Gebruiker/.zcode/backup/startup-dietician-20261113/atlas-brain-tunnel.export.xml`
- `.zcode/backup/atlas-gate-startup.cmd.bak-20261113` → uncomment the `ssh -L 4100` line
- `.zcode/backup/claude.json.bak-20261113-brainport` → brain port back to 8765
- Edge fallback: `open-all-cloud.cmd`; `open-all.cmd.bak-20261113-localfirst` + `hosts.bak` staged per log:855 but **not found on disk at check time** (searched Desktop, `C:/atlas`, `atlas-ai`, `tmp`, Startup; `drivers/etc` holds only older `hosts.bak*`)
- Hetzner atlas-01 (195.201.25.64) DEAD since ~11-09 — never SSH it; stack lives in nebula WSL `/srv/atlas/stacks/<name>`

**Collector discrepancies.** The collector ask said "~470" KeePass entries (unsupported — see ch. 2 size note; ledger ~276, log:842), "6" indexed memory files (index lists 10), "OpenCode on 11-13" (none — OpenBot is log:838, not 837; grep-verified, ch. 4).

## Still open

1. **External-site password rotation (~18 sites)** — still on `Ovv-bolocos11!`/`Guercif77!`/`Alhamdoulilah1!`; per-site browser rotation (vimexx, hnvi, mdl-itmg, pinportal, troostwijk×2, ns.nl, facebook, odoo.com, mollie, maxicom, exact, dwservice, myparcel, freelance, ibc); operator must be present for captchas/2FA (`memory/password-scheme-alh.md`).
2. **chatwoot + stalwart SSO providers** — last 2 of 6 own-login apps; create via `ak shell` at the main-agent gate (flash agents lack an API token) (dwfrun-ff1ad64d).
3. **authentik `settings.py:245` session patch** — re-apply on every authentik image update (the `SESSION_EXPIRE_AT_BROWSER_CLOSE` env var does not work; rollback = re-run the patch).
4. **Purge `C:/Users/Gebruiker/tmp/ext-backup`** — after ~1 week from 2026-11-13.

Smaller pendings: BookStack first SSO login + claim/replace built-in `admin@admin.com`; Stalwart webmail (`mail.atlascorporation.org`) not publicly routed — web UI times out, SMTP/IMAP unaffected; KeePassXC-Browser autofill (Quick Unlock already on since 11-14).