# atlas-odoo-bridge

Python scripts that run on atlas-01 at `/opt/atlas/odoo_bridge` (per the `run_*.sh` runners), bridging Odoo (XML-RPC `127.0.0.1:8069`) with the AtlasWorks WooCommerce shop and supplier pipelines. `complies_order_bridge.py` converts Odoo purchase orders for the Complies vendor into Complies dropship orders — default `--dry-run`; `--live` needs `COMPLIES_ORDER_LIVE=1`, the armed flag file and `--db atlas`, capped at 1 order/run and EUR 2500/day, with a kill-switch file. `odoo_wc_bridge.py` syncs products/orders/stock to WooCommerce (`--init-products`, `--sync-orders`, `--sync-stock`, `--sync-all`). `supplier_catalog_import.py` publishes Complies/Maxicom/Gobytes catalogs to atlasworks.nl. No package manifest — run scripts directly with `python3`; tests are unittest files (`python3 test_complies_order_bridge.py`). Private Atlas infrastructure; plaintext credentials are present in the repo.

Status: Forgejo `main` HEAD `5a713836`, last updated 2026-10-31.
