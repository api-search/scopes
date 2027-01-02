---
authorization_urls: []
description: ''
docs: https://synder.com/help/connect-your-ai-assistant-to-synder-mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Synder Scopes
name_suffix: OAuth Scopes
note: Synder documents access levels and permissions chosen when an MCP connection or access token is created, rather than OAuth scope strings. The authorization server metadata publishes no scopes_supported.
oauth_evidence: true
overview: 'Synder publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Synder API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Synder
provider_slug: synder
schemes: []
scope_count: 3
scope_names:
- Read only
- Full access
- Custom
scopes:
- description: 'The assistant can only look: syncs, transactions, settings, reports, and billing. It cannot change anything.'
  flows: []
  scope: Read only
- description: Everything in Read only, plus the ability to change settings, sync, roll back, resync, and import.
  flows: []
  scope: Full access
- description: Tick the exact permissions one by one.
  flows: []
  scope: Custom
slug: synder-scopes
source_filename: synder-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://synder.com/help/connect-your-ai-assistant-to-synder-mcp/\ndocs: https://synder.com/help/connect-your-ai-assistant-to-synder-mcp/\nnote: Synder documents access levels and permissions chosen when an MCP connection or access token is created, rather than OAuth scope strings. The authorization server metadata publishes no scopes_supported.\nscopes:\n- name: Read only\n  description: 'The assistant can only look: syncs, transactions, settings, reports, and billing. It cannot change anything.'\n- name: Full access\n  description: Everything in Read only, plus the ability to change settings, sync, roll back, resync, and import.\n- name: Custom\n  description: Tick the exact permissions one by one.\n  permissions:\n  - Settings\n  - Transactions\n  - Syncs\n  - Imports\n  - Reports\n  - Billing\n  - Reconciliation\n  - Smart Rules\n  - Accounting firm\n"
source_yaml_url: https://artifacts.apis.io/synder/scopes/synder-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Accounting
- Bookkeeping
- E-Commerce
- Reconciliation
- Revenue Recognition
- MCP
- Fintech
token_bound: false
token_urls: []
---
