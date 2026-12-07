# Odoo 20 Engineering Log

## 2026-12-07 — Port `flousflow_documents` from 19.0 to 20.0

- Evidence inspected: Odoo 20 source at `/Users/mohamedgamal/Desktop/odoo20`,
  addon manifest, models/controllers, XML views, security, translations and
  the existing module tests.
- Decisions: bumped the manifest to `20.0.1.0.0`; migrated ACL CSV data to
  Odoo 20 `ir.access`; replaced the removed `ir.rule` records with global
  `ir.access` restrictions; adapted `ir.attachment.datas` to `raw`, typed
  `ir.config_parameter` getters, the kanban `t-esc` restriction, and preserved
  copy names explicitly because Odoo 20 otherwise appends “(copy)”.
- Verification: disposable database `ff_documents_o20_20261207`; command used
  `odoo-bin --test-enable --test-tags=/flousflow_documents -i flousflow_documents
  --stop-after-init`; result `43 tests, 0 failed, 0 error(s)`.
- Boundaries: no production database, Apps review, external email delivery or
  portal browser flow was exercised in this port; the local Odoo service was
  not restarted.
