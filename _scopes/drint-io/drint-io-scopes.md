---
api_specs:
- filename: drint-io-account-api-openapi.yml
  format: yaml
  label: Drint Account API
  slug: drint-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-account-api-openapi.yml
- filename: drint-io-dielines-api-openapi.yml
  format: yaml
  label: Drint Dielines API
  slug: drint-io-dielines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-dielines-api-openapi.yml
- filename: drint-io-mockups-api-openapi.yml
  format: yaml
  label: Drint Mockups API
  slug: drint-io-mockups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-mockups-api-openapi.yml
authorization_urls: []
description: ''
docs: https://drint.io/help/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Drint Scopes
name_suffix: OAuth Scopes
note: Scopes are published in the OAuth authorization-server and protected-resource metadata for the Drint MCP server; the REST API uses bearer API keys, not OAuth.
oauth_evidence: true
overview: 'Drint publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Drint API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Drint
provider_slug: drint-io
schemes: []
scope_count: 3
scope_names:
- drint
- drint.read
- offline_access
scopes:
- description: Account access for the Drint MCP server (advertised in scopes_supported; the provider publishes no per-scope description).
  flows: []
  scope: drint
- description: Read access for the Drint MCP server (advertised in scopes_supported; no per-scope description published).
  flows: []
  scope: drint.read
- description: Refresh tokens (authorization server supports the refresh_token grant).
  flows: []
  scope: offline_access
slug: drint-io-scopes
source_filename: drint-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://drint.io/.well-known/oauth-authorization-server\ndocs: https://drint.io/help/mcp\nnote: Scopes are published in the OAuth authorization-server and protected-resource metadata for the Drint MCP server; the REST API uses bearer API keys, not OAuth.\nscopes:\n- name: drint\n  description: Account access for the Drint MCP server (advertised in scopes_supported; the provider publishes no per-scope description).\n  resource: https://drint.io/mcp\n- name: drint.read\n  description: Read access for the Drint MCP server (advertised in scopes_supported; no per-scope description published).\n  resource: https://drint.io/mcp\n- name: offline_access\n  description: Refresh tokens (authorization server supports the refresh_token grant).\n  resource: https://drint.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/drint-io/scopes/drint-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Packaging Design
- Mockups
- Dielines
- Print
- 3D
- Design Tools
- MCP
- Labeling Compliance
- Print on Demand
token_bound: false
token_urls: []
---
