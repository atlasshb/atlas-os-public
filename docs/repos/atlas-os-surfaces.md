# atlas-os-surfaces

Operator surfaces on atlas-01, kept in version control here and deployed to live paths. Components: REACH map app at `command.atlascorporation.nl/os/apps/map/` (behind Authentik); portal at `/opt/atlas/dashboard/portal.html`; two feed generators — `ops/atlas_ops_data.py` (Odoo JSON-RPC → `atlas_data.json` + `leads-pins.json`) and `ops/ai_stack_feed.py` (cerebras/brain.db/control-room → `ai-stack.json`) — each on a 5-minute systemd timer; Caddy command-domain block in `caddy/` as reference copy.

## Run

On atlas-01 as root, from a checkout: `./deploy.sh` — copies the feeds and portal, rsyncs `map-app/` to `/var/www/atlasoperations.nl/private/`, runs `caddy validate`, reloads Caddy, prints timer states.

## Status

Private Forgejo repo, default branch `main`, last updated 2026-09-14 (API). No GitHub mirror: held on gitleaks findings, so this Forgejo and atlas-01 are the only copies.
