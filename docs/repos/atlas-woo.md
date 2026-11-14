## atlas-woo

**What/why:** Could not be determined this session. The Forgejo host `atlas-01` was unreachable: `tailscale status` reports `atlas-01 … offline, last seen 4d ago`, and both `ssh atlas-01` (195.201.25.64:22, timed out twice) and the tailnet route (`ping atlas-01.tailab40ed.ts.net` → 100.93.16.81, 100% loss; SSH port 2222 timed out) failed. The API description/updated date could therefore not be read. No local checkout exists: `ls C:/Users/Gebruiker/dev/` lists no `atlas-woo`, and `find … -iname "*atlas-woo*"` (plus a broader `*woo*` pass) found nothing. No memory notes reference it (`grep -ri atlas-woo C:/Users/Gebruiker/AI/memory/` → empty), and there is no GitHub mirror (`api.github.com/repos/atlasshb/atlas-woo` → 404).

**Run:** Unknown — no manifest (package.json/pyproject/compose) was available to inspect.

**Status:** Blocked on host availability; re-run this card once atlas-01 is back online.
