---
api_specs:
- filename: sakneen-compounds-api-openapi.yml
  format: yaml
  label: Sakneen Compounds API
  slug: sakneen-compounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-compounds-api-openapi.yml
- filename: sakneen-health-api-openapi.yml
  format: yaml
  label: Sakneen Health API
  slug: sakneen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-health-api-openapi.yml
- filename: sakneen-leads-api-openapi.yml
  format: yaml
  label: Sakneen Leads API
  slug: sakneen-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-leads-api-openapi.yml
- filename: sakneen-reservations-api-openapi.yml
  format: yaml
  label: Sakneen Reservations API
  slug: sakneen-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-reservations-api-openapi.yml
- filename: sakneen-units-api-openapi.yml
  format: yaml
  label: Sakneen Units API
  slug: sakneen-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-units-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developers.sakneen.com/docs/mcp-connector
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Sakneen Scopes
name_suffix: OAuth Scopes
note: Scopes apply to the MCP connector's OAuth authorization server only; the REST External API uses an api-key header and has no scopes. Neither the well-known documents nor the docs describe what each scope grants.
oauth_evidence: true
overview: 'Sakneen publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sakneen API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sakneen
provider_slug: sakneen
schemes: []
scope_count: 2
scope_names:
- api
- data
scopes:
- description: ''
  flows: []
  scope: api
- description: ''
  flows: []
  scope: data
slug: sakneen-scopes
source_filename: sakneen-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://mcp.sakneen.com/.well-known/oauth-protected-resource/mcp\n- https://mcp.sakneen.com/.well-known/oauth-authorization-server\ndocs: https://developers.sakneen.com/docs/mcp-connector\nnote: Scopes apply to the MCP connector's OAuth authorization server only; the REST External API uses an api-key header and has no scopes. Neither the well-known documents nor the docs describe what each scope grants.\nscopes:\n- name: api\n  description: null\n  applies_to: https://mcp.sakneen.com/mcp\n- name: data\n  description: null\n  applies_to: https://mcp.sakneen.com/mcp\n"
source_yaml_url: https://artifacts.apis.io/sakneen/scopes/sakneen-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Real Estate
- PropTech
- Property Developers
- Brokerages
- Inventory
- Leads
- Reservations
- Webhook
- MCP
token_bound: false
token_urls: []
---
