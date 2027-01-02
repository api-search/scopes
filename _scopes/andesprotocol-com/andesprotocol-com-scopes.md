---
api_specs:
- filename: andesprotocol-com-agents-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Agents API
  slug: andesprotocol-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-agents-api-openapi.yml
- filename: andesprotocol-com-health-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Health API
  slug: andesprotocol-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-health-api-openapi.yml
- filename: andesprotocol-com-mandates-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Mandates API
  slug: andesprotocol-com-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-mandates-api-openapi.yml
- filename: andesprotocol-com-oauth-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) OAuth API
  slug: andesprotocol-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-oauth-api-openapi.yml
- filename: andesprotocol-com-organizations-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Organizations API
  slug: andesprotocol-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-organizations-api-openapi.yml
- filename: andesprotocol-com-receipts-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Receipts API
  slug: andesprotocol-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-receipts-api-openapi.yml
- filename: andesprotocol-com-review-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Review API
  slug: andesprotocol-com-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-review-api-openapi.yml
- filename: andesprotocol-com-verify-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Verify API
  slug: andesprotocol-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-verify-api-openapi.yml
- filename: andesprotocol-com-well-known-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) .well Known API
  slug: andesprotocol-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.andesprotocol.com/tools.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Andes Protocol - Chilean issuers (CMF) Scopes
name_suffix: OAuth Scopes
note: A missing scope answers 403 insufficient_scope (tools.md).
oauth_evidence: true
overview: 'Andes Protocol - Chilean issuers (CMF) publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Andes Protocol - Chilean issuers (CMF) API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Andes Protocol - Chilean issuers (CMF)
provider_slug: andesprotocol-com
schemes: []
scope_count: 4
scope_names:
- history:read
- tenders:read
- fit:assess
- tenders:watch
scopes:
- description: CMF server resource scope; on the procurement server covers buyer_history, supplier_history and market_signals
  flows: []
  scope: history:read
- description: search_tenders, get_tender_detail (procurement server)
  flows: []
  scope: tenders:read
- description: assess_fit and prepare_quote (procurement server)
  flows: []
  scope: fit:assess
- description: Listed in AndesPass scopes_supported; the watch tools are documented as planned
  flows: []
  scope: tenders:watch
slug: andesprotocol-com-scopes
source_filename: andesprotocol-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.andesprotocol.com/tools.md\n- https://pass.andesprotocol.com/.well-known/oauth-authorization-server\n- https://mcp.andesprotocol.com/.well-known/oauth-protected-resource/cmf/mcp\ndocs: https://www.andesprotocol.com/tools.md\nscopes:\n- name: history:read\n  description: CMF server resource scope; on the procurement server covers buyer_history, supplier_history and market_signals\n  resources:\n  - https://mcp.andesprotocol.com/cmf/mcp\n  - https://mcp.andesprotocol.com/mcp\n- name: tenders:read\n  description: search_tenders, get_tender_detail (procurement server)\n  resources:\n  - https://mcp.andesprotocol.com/mcp\n- name: fit:assess\n  description: assess_fit and prepare_quote (procurement server)\n  resources:\n  - https://mcp.andesprotocol.com/mcp\n- name: tenders:watch\n  description: Listed in AndesPass scopes_supported; the watch tools are documented as planned\n  resources: []\nnote: A missing scope\
  \ answers 403 insufficient_scope (tools.md).\n"
source_yaml_url: https://artifacts.apis.io/andesprotocol-com/scopes/andesprotocol-com-scopes.yml
summary_line: 4 scopes
tags:
- Company
- MCP
- Financial Regulators
- Chile
- Securities Issuers
- Public Procurement
- Corporate Data
- AI Agents
- OAuth
token_bound: false
token_urls: []
---
