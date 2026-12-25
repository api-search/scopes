---
api_specs:
- filename: slicker-ingestservice-api-openapi.yml
  format: yaml
  label: Slicker Ingest Service API
  slug: slicker-ingestservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-ingestservice-api-openapi.yml
- filename: slicker-pause-collection-api-openapi.yml
  format: yaml
  label: Slicker Pause Collection API
  slug: slicker-pause-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-pause-collection-api-openapi.yml
- filename: slicker-publicapiservice-api-openapi.yml
  format: yaml
  label: Slicker Public API Service API
  slug: slicker-publicapiservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-publicapiservice-api-openapi.yml
- filename: slicker-recovery-action-api-openapi.yml
  format: yaml
  label: Slicker Recovery Action API
  slug: slicker-recovery-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-recovery-action-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.slickerhq.com/mcp/connect
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Slicker Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Slicker publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Slicker API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Slicker
provider_slug: slicker
schemes: []
scope_count: 2
scope_names:
- slicker:read
- slicker:alerts:write
scopes:
- description: read your organization's subscriptions, invoices, payments, recovery actions, analytics, and alerts.
  flows: []
  scope: slicker:read
- description: create, edit, enable, disable, and archive alert rules. You only grant this if you choose it during sign-in.
  flows: []
  scope: slicker:alerts:write
slug: slicker-scopes
source_filename: slicker-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.slickerhq.com/mcp/privacy\ndocs: https://docs.slickerhq.com/mcp/connect\napplies_to: Slicker MCP server OAuth sign-in (https://api.slickerhq.com/mcp). The REST OpenAPI contracts declare only bearer API-key auth and no oauth2 scheme.\nscopes:\n- name: slicker:read\n  description: read your organization's subscriptions, invoices, payments, recovery actions, analytics, and alerts.\n  source: https://docs.slickerhq.com/mcp/privacy\n- name: slicker:alerts:write\n  description: create, edit, enable, disable, and archive alert rules. You only grant this if you choose it during sign-in.\n  source: https://docs.slickerhq.com/mcp/privacy\n"
source_yaml_url: https://artifacts.apis.io/slicker/scopes/slicker-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Payments
- Failed Payment Recovery
- Dunning
- Payment Analytics
- Subscriptions
- Billing
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
