---
api_specs:
- filename: filmstills-io-clips-api-openapi.yml
  format: yaml
  label: filmstills Clips API
  slug: filmstills-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-clips-api-openapi.yml
- filename: filmstills-io-films-api-openapi.yml
  format: yaml
  label: filmstills Films API
  slug: filmstills-io-films-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-films-api-openapi.yml
- filename: filmstills-io-saved-api-openapi.yml
  format: yaml
  label: filmstills Saved API
  slug: filmstills-io-saved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-saved-api-openapi.yml
- filename: filmstills-io-search-api-openapi.yml
  format: yaml
  label: filmstills Search API
  slug: filmstills-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-search-api-openapi.yml
- filename: filmstills-io-shots-api-openapi.yml
  format: yaml
  label: filmstills Shots API
  slug: filmstills-io-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-shots-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: filmstills Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares only an http bearer key; OAuth applies to the MCP server.
oauth_evidence: true
overview: 'filmstills publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the filmstills API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: filmstills
provider_slug: filmstills-io
schemes: []
scope_count: 1
scope_names:
- mcp:use
scopes:
- description: Use the filmstills MCP server on behalf of the signed-in account.
  flows: []
  scope: mcp:use
slug: filmstills-io-scopes
source_filename: filmstills-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://filmstills.io/.well-known/oauth-authorization-server\n- https://filmstills.io/.well-known/oauth-protected-resource\nscopes:\n- name: mcp:use\n  description: Use the filmstills MCP server on behalf of the signed-in account.\n  surface: MCP\nnote: The REST OpenAPI declares only an http bearer key; OAuth applies to the MCP server.\n"
source_yaml_url: https://artifacts.apis.io/filmstills-io/scopes/filmstills-io-scopes.yml
summary_line: 1 scope
tags:
- Film
- Image
- Search
- Media
- Video
- MCP
- Creative Tools
- Reference Images
token_bound: false
token_urls: []
---
