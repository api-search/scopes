---
api_specs:
- filename: indebt-io-account-api-openapi.yml
  format: yaml
  label: Indebtio Account API
  slug: indebt-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-account-api-openapi.yml
- filename: indebt-io-briefing-api-openapi.yml
  format: yaml
  label: Indebtio Briefing API
  slug: indebt-io-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-briefing-api-openapi.yml
- filename: indebt-io-debts-api-openapi.yml
  format: yaml
  label: Indebtio Debts API
  slug: indebt-io-debts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-debts-api-openapi.yml
- filename: indebt-io-export-api-openapi.yml
  format: yaml
  label: Indebtio Export API
  slug: indebt-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-export-api-openapi.yml
- filename: indebt-io-nudges-api-openapi.yml
  format: yaml
  label: Indebtio Nudges API
  slug: indebt-io-nudges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-nudges-api-openapi.yml
- filename: indebt-io-payments-api-openapi.yml
  format: yaml
  label: Indebtio Payments API
  slug: indebt-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-payments-api-openapi.yml
- filename: indebt-io-reminders-api-openapi.yml
  format: yaml
  label: Indebtio Reminders API
  slug: indebt-io-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-reminders-api-openapi.yml
- filename: indebt-io-webhooks-api-openapi.yml
  format: yaml
  label: Indebtio Webhooks API
  slug: indebt-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indebt-io/openapi/indebt-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Indebtio Scopes
name_suffix: OAuth Scopes
note: REST API uses bearer API keys that are read-only or read-and-change; OAuth scopes apply to assistant connections.
oauth_evidence: true
overview: 'Indebtio publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Indebtio API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Indebtio
provider_slug: indebt-io
schemes: []
scope_count: 3
scope_names:
- read
- write
- offline_access
scopes:
- description: Read debts (scope requested in the MCP 401 challenge).
  flows: []
  scope: read
- description: 'Create and change (user guide: "leave Create and change ticked").'
  flows: []
  scope: write
- description: Refresh tokens.
  flows: []
  scope: offline_access
slug: indebt-io-scopes
source_filename: indebt-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://indebt.io/.well-known/oauth-authorization-server\nname: Indebtio OAuth scopes\nsurface: MCP server https://indebt.io/mcp\nscopes:\n- name: read\n  description: Read debts (scope requested in the MCP 401 challenge).\n- name: write\n  description: 'Create and change (user guide: \"leave Create and change ticked\").'\n- name: offline_access\n  description: Refresh tokens.\nnote: REST API uses bearer API keys that are read-only or read-and-change; OAuth scopes apply to assistant connections.\n"
source_yaml_url: https://artifacts.apis.io/indebt-io/scopes/indebt-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Personal Finance
- IOU
- Debt Tracking
- Reminders
- MCP
- Open Source
- Webhook
token_bound: false
token_urls: []
---
