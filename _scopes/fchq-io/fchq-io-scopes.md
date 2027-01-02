---
api_specs:
- filename: fchq-io-creators-api-openapi.yml
  format: yaml
  label: FCHQ Creators API
  slug: fchq-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-creators-api-openapi.yml
- filename: fchq-io-discover-api-openapi.yml
  format: yaml
  label: FCHQ Discover API
  slug: fchq-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-discover-api-openapi.yml
- filename: fchq-io-fortnite-api-openapi.yml
  format: yaml
  label: FCHQ Fortnite API
  slug: fchq-io-fortnite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-fortnite-api-openapi.yml
- filename: fchq-io-genres-api-openapi.yml
  format: yaml
  label: FCHQ Genres API
  slug: fchq-io-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-genres-api-openapi.yml
- filename: fchq-io-maps-api-openapi.yml
  format: yaml
  label: FCHQ Maps API
  slug: fchq-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-maps-api-openapi.yml
- filename: fchq-io-meta-api-openapi.yml
  format: yaml
  label: FCHQ Meta API
  slug: fchq-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-meta-api-openapi.yml
- filename: fchq-io-search-api-openapi.yml
  format: yaml
  label: FCHQ Search API
  slug: fchq-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-search-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: FCHQ Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the MCP server only (optional sign-in for a personal allowance); the Data API uses Bearer API keys with no scopes.
oauth_evidence: true
overview: 'FCHQ publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the FCHQ API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FCHQ
provider_slug: fchq-io
schemes: []
scope_count: 1
scope_names:
- fchq.read
scopes:
- description: Read access to FCHQ data through the MCP server (scopes_supported in the protected-resource and authorization-server metadata).
  flows: []
  scope: fchq.read
slug: fchq-io-scopes
source_filename: fchq-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.fchq.io/.well-known/oauth-protected-resource\n- https://mcp.fchq.io/.well-known/oauth-authorization-server\nnote: OAuth applies to the MCP server only (optional sign-in for a personal allowance); the Data API uses Bearer API keys with no scopes.\nscopes:\n- name: fchq.read\n  description: Read access to FCHQ data through the MCP server (scopes_supported in the protected-resource and authorization-server metadata).\n  applies_to: https://mcp.fchq.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/fchq-io/scopes/fchq-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Gaming
- Fortnite
- Analytics
- Game Data
- MCP
- Creators
- Metrics
token_bound: false
token_urls: []
---
