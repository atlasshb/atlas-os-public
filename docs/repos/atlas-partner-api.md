# atlas-partner-api

FastAPI service (v1.0.0) that receives partner invoice intakes — invoices, fee statements, events — over an HMAC-authenticated, scoped API (`invoices`, `fee_statements`, `events`, `merchants.read`). Parses UBL, validates totals and merchant mapping, persists raw bodies plus SQLite intake records behind idempotency keys. Ships a pull-only PinPortal Partner-API v1 client (`pv_client.py`, nightly transaction pull via `pv_pull.py`), an email intake bridge, monthly rebill tooling and the `partnerctl.py` admin CLI (raw API keys printed once, stored as sha256).

Run: `pip install -r requirements.txt`, then `uvicorn main:app` — binds `127.0.0.1:8146` behind Caddy, which strips the `/api/partner/v1` prefix (per the `main.py` docstring). Spec: `spec/openapi.yaml`. Tests: `pytest` (133 test functions under `tests/`; not run in this session).

Status: private Forgejo repo, branch `main`, last push 2026-10-15 (`9ed67a7`, "docs: stub README" — this README is still that stub).
