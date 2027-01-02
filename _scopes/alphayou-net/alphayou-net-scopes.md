---
api_specs:
- filename: alphayou-net-products-api-openapi.yml
  format: yaml
  label: AlphaYou Products API
  slug: alphayou-net-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-products-api-openapi.yml
- filename: alphayou-net-traders-api-openapi.yml
  format: yaml
  label: AlphaYou Traders API
  slug: alphayou-net-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-traders-api-openapi.yml
- filename: alphayou-net-alphayou-api-openapi.yml
  format: yaml
  label: AlphaYou Alpha You API
  slug: alphayou-net-alphayou-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-alphayou-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AlphaYou Scopes
name_suffix: OAuth Scopes
note: The provider publishes the scope in its discovery documents, with no scope reference page.
oauth_evidence: true
overview: 'AlphaYou publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the AlphaYou API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AlphaYou
provider_slug: alphayou-net
schemes: []
scope_count: 1
scope_names:
- research:read
scopes:
- description: Read-only AlphaYou research on the hosted MCP server.
  flows: []
  scope: research:read
slug: alphayou-net-scopes
source_filename: alphayou-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://alphayou.net/.well-known/oauth-authorization-server\n- https://api.alphayou.net/.well-known/oauth-protected-resource\ndocs: null\nscopes:\n- name: research:read\n  description: Read-only AlphaYou research on the hosted MCP server.\n  resource: https://api.alphayou.net/api/v1/mcp\nnote: The provider publishes the scope in its discovery documents, with no scope reference page.\n"
source_yaml_url: https://artifacts.apis.io/alphayou-net/scopes/alphayou-net-scopes.yml
summary_line: 1 scope
tags:
- Finance
- Stock Research
- Trading Tools
- Market Analytics
- Alerts
- SEC Filings
- MCP
token_bound: false
token_urls: []
---
