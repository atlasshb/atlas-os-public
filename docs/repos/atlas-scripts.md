## chaib/atlas-scripts

Utility scripts for the Atlas stack. No local checkout under `C:/Users/Gebruiker/dev` (checked `ls` + `find -iname "*atlas-script*"`); the repo maps to `/opt/atlas/scripts/` on atlas-01, moved there from `/tmp` by commit `cd032ad` (runbooks wiki export, `105-runbooks.md:734`).

**What:** flat Python/PowerShell/shell helpers, no package.json/pyproject observed — files from the 2026-09-20 gitleaks triage (`089-atlas-os.md:1524`): `atlas_console_api.py`, `codebase_mem_bridge.py`, `ctxcache.py`, `flywheel.py`, `gmc_investigate.py`, `triangle_mcp.py`, `onboard_new_member.py`, `firefly_import.sh`, `fix-nebula-opencode.ps1`.

**Why:** one-off operational automation (API bridges, investigations, onboarding, import jobs), not an installable package.

**Run:** per script; no shared entrypoint confirmed.

**Status:** private on Forgejo (unauthenticated API returns "not found"); held out of the GitHub mirror on gitleaks findings — up to 8 credentials across 3 commits pending rotate-and-purge (`git-backup-and-repo-hygiene.md:70,85`). Forgejo API description/updated date not obtained: atlas-01 SSH was down during this card.
