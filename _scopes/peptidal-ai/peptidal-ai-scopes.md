---
api_specs:
- filename: peptidal-ai-health-json-api-openapi.yml
  format: yaml
  label: Peptidal Health.json API
  slug: peptidal-ai-health-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-health-json-api-openapi.yml
- filename: peptidal-ai-mcp-api-openapi.yml
  format: yaml
  label: Peptidal MCP API
  slug: peptidal-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-mcp-api-openapi.yml
- filename: peptidal-ai-well-known-api-openapi.yml
  format: yaml
  label: Peptidal .well Known API
  slug: peptidal-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://peptidal.ai/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Peptidal Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Peptidal publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Peptidal API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Peptidal
provider_slug: peptidal-ai
schemes: []
scope_count: 2
scope_names:
- peptides.read
- peptides.transact
scopes:
- description: Listed in scopes_supported of the protected-resource metadata; requested with peptides.transact on the client-credentials token.
  flows: []
  scope: peptides.read
- description: Requested on the client-credentials token for the transacting tools (find_licensed_supplier, get_availability, get_price, get_lot_coa, create_order_intent, a2a_handoff).
  flows: []
  scope: peptides.transact
slug: peptidal-ai-scopes
source_filename: peptidal-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://peptidal.ai/.well-known/oauth-protected-resource\n- https://peptidal.ai/auth.md\ndocs: https://peptidal.ai/auth.md\nscopes:\n- name: peptides.read\n  description: Listed in scopes_supported of the protected-resource metadata; requested with peptides.transact on the client-credentials token.\n- name: peptides.transact\n  description: Requested on the client-credentials token for the transacting tools (find_licensed_supplier, get_availability, get_price, get_lot_coa, create_order_intent, a2a_handoff).\n"
source_yaml_url: https://artifacts.apis.io/peptidal-ai/scopes/peptidal-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Peptides
- Pharmaceuticals
- Regulatory Compliance
- MCP
- A2A
- Agentic Commerce
- x402
token_bound: false
token_urls: []
---
