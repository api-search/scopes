---
api_specs:
- filename: looqme-io-authentication-api-openapi.yml
  format: yaml
  label: LOOQME Authentication API
  slug: looqme-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-authentication-api-openapi.yml
- filename: looqme-io-search-api-openapi.yml
  format: yaml
  label: LOOQME Search API
  slug: looqme-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-search-api-openapi.yml
- filename: looqme-io-usage-api-openapi.yml
  format: yaml
  label: LOOQME Usage API
  slug: looqme-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looqme-io/openapi/looqme-io-usage-api-openapi.yml
authorization_urls: []
description: ''
docs: https://getbuzz.looqme.io/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: LOOQME Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the GetBuzz MCP server only (one-click clients); the REST API uses a static token. Scopes are as advertised in the authorization-server and protected-resource metadata; descriptions are not published.
oauth_evidence: true
overview: 'LOOQME publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LOOQME API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LOOQME
provider_slug: looqme-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: ''
  flows: []
  scope: mcp:read
- description: ''
  flows: []
  scope: mcp:write
slug: looqme-io-scopes
source_filename: looqme-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.looqme.io/.well-known/oauth-authorization-server\ndocs: https://getbuzz.looqme.io/\nnote: OAuth applies to the GetBuzz MCP server only (one-click clients); the REST API uses a static token. Scopes are as advertised in the authorization-server and protected-resource metadata; descriptions are not published.\nscopes:\n- name: mcp:read\n  applies_to: https://getbuzz.looqme.io/mcp\n  evidence: https://getbuzz.looqme.io/.well-known/oauth-protected-resource\n- name: mcp:write\n  applies_to: https://getbuzz.looqme.io/mcp\n  evidence: https://getbuzz.looqme.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/looqme-io/scopes/looqme-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Media Monitoring
- Social Listening
- Brand Monitoring
- Search
- MCP
- Ukraine
token_bound: false
token_urls: []
---
