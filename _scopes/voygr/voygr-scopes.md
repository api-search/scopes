---
api_specs:
- filename: voygr-core-api-openapi.yml
  format: yaml
  label: VOYGR Places API
  slug: voygr-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voygr/openapi/voygr-core-api-openapi.yml
- filename: voygr-calls-api-openapi.yml
  format: yaml
  label: VOYGR PlaceCall API
  slug: voygr-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voygr/openapi/voygr-calls-api-openapi.yml
- filename: voygr-sub-accounts-api-openapi.yml
  format: yaml
  label: VOYGR Sub-Accounts API
  slug: voygr-sub-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voygr/openapi/voygr-sub-accounts-api-openapi.yml
authorization_urls: []
description: ''
docs: https://api.voygr.tech/docs/authentication/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: VOYGR Scopes
name_suffix: OAuth Scopes
note: Scopes apply to the MCP servers only; the REST API uses an API key with no scopes. The metadata publishes names without descriptions.
oauth_evidence: true
overview: 'VOYGR publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the VOYGR API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VOYGR
provider_slug: voygr
schemes: []
scope_count: 3
scope_names:
- calls:place
- places:read
- offline_access
scopes:
- description: ''
  flows: []
  scope: calls:place
- description: ''
  flows: []
  scope: places:read
- description: ''
  flows: []
  scope: offline_access
slug: voygr-scopes
source_filename: voygr-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://api.voygr.tech/.well-known/oauth-protected-resource\n- https://api.voygr.tech/.well-known/oauth-protected-resource/places/mcp\ndocs: https://api.voygr.tech/docs/authentication/\nnote: Scopes apply to the MCP servers only; the REST API uses an API key with no scopes. The metadata publishes\n  names without descriptions.\nscopes:\n- name: calls:place\n  resources:\n  - https://api.voygr.tech/mcp\n- name: places:read\n  resources:\n  - https://api.voygr.tech/mcp\n  - https://api.voygr.tech/places/mcp\n- name: offline_access\n  resources:\n  - https://api.voygr.tech/mcp\n  - https://api.voygr.tech/places/mcp\n"
source_yaml_url: https://artifacts.apis.io/voygr/scopes/voygr-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Location Intelligence
- POI
- Data Enrichment
- Data Validation
- Geospatial
- Places
- AI Agents
- Agent Skills
- Voice AI
- Telephony
- Outbound Calls
- Business Validation
- Y Combinator
- Lead Generation
- MCP
token_bound: false
token_urls: []
---
