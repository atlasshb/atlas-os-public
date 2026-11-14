## atlas-caddy

Source of truth for the Atlas reverse proxy: a single `Caddyfile` (2306 lines, 134 site blocks, 3 snippets: `control_room_token`, `sec_headers_full`, `staging_auth`) that routes HTTPS/redirects for the Atlas domains — WordPress shops (atlasworks.nl), Odoo, Forgejo, Nextcloud, Authentik SSO, Stalwart mail, n8n, MeshCentral, and per-project staging hosts under the CENTRAL STAGING section. `staging-ports.md` is the staging port registry and how-to. 51 dated `Caddyfile.bak-*` files serve as manual change snapshots; they are not releases.

**Run:** edit the deployed `/etc/caddy/Caddyfile`, then validate and reload: `caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile && systemctl reload caddy` (per `staging-ports.md` step 3).

**Status:** private Forgejo repo (`chaib/atlas-caddy`), default branch `main`, no build tooling, last updated 2026-10-15.
