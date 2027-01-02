---
api_specs:
- filename: cyberforward-us-account-api-openapi.yml
  format: yaml
  label: CyberForward Account API
  slug: cyberforward-us-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-account-api-openapi.yml
- filename: cyberforward-us-receipts-api-openapi.yml
  format: yaml
  label: CyberForward Receipts API
  slug: cyberforward-us-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-receipts-api-openapi.yml
- filename: cyberforward-us-tools-api-openapi.yml
  format: yaml
  label: CyberForward Tools API
  slug: cyberforward-us-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-tools-api-openapi.yml
- filename: cyberforward-us-top-up-api-openapi.yml
  format: yaml
  label: CyberForward Top Up API
  slug: cyberforward-us-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-top-up-api-openapi.yml
authorization_urls: []
description: ''
docs: https://cyberforward.us/agents/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CyberForward Scopes
name_suffix: OAuth Scopes
note: 'Not OAuth: these are scopes on the CyberForward workspace API key the caller passes as cyberforward_key to the cf_* tools. Agent Desk keys themselves are unscoped bearer keys.'
oauth_evidence: true
overview: 'CyberForward publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CyberForward API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CyberForward
provider_slug: cyberforward-us
schemes: []
scope_count: 5
scope_names:
- read:shipments
- read:tracking
- read:quotes
- read:documents
- write:quote_requests
scopes:
- description: ''
  flows: []
  scope: read:shipments
- description: ''
  flows: []
  scope: read:tracking
- description: ''
  flows: []
  scope: read:quotes
- description: ''
  flows: []
  scope: read:documents
- description: ''
  flows: []
  scope: write:quote_requests
slug: cyberforward-us-scopes
source_filename: cyberforward-us-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://cyberforward.us/agents/docs\n- openapi/cyberforward-us-openapi.yml\ndocs: https://cyberforward.us/agents/docs\nnote: 'Not OAuth: these are scopes on the CyberForward workspace API key the caller passes as cyberforward_key to the cf_* tools. Agent Desk keys themselves are unscoped bearer keys.'\nscopes:\n- scope: read:shipments\n  operations:\n  - cf_list_shipments\n- scope: read:tracking\n  operations:\n  - cf_get_tracking\n- scope: read:quotes\n  operations:\n  - cf_list_quotes\n  - cf_get_quote_request\n- scope: read:documents\n  operations:\n  - cf_list_documents\n- scope: write:quote_requests\n  operations:\n  - cf_create_quote_request\n"
source_yaml_url: https://artifacts.apis.io/cyberforward-us/scopes/cyberforward-us-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Freight Forwarding
- Logistics
- Shipping
- Sanctions Screening
- MCP
- AI Agents
- Warehousing
token_bound: false
token_urls: []
---
