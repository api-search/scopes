---
api_specs:
- filename: exgo-io-ai-api-openapi.yml
  format: yaml
  label: EX & GO AI API
  slug: exgo-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-ai-api-openapi.yml
- filename: exgo-io-categories-api-openapi.yml
  format: yaml
  label: EX & GO Categories API
  slug: exgo-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-categories-api-openapi.yml
- filename: exgo-io-listings-api-openapi.yml
  format: yaml
  label: EX & GO Listings API
  slug: exgo-io-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-listings-api-openapi.yml
- filename: exgo-io-live-api-openapi.yml
  format: yaml
  label: EX & GO Live API
  slug: exgo-io-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-live-api-openapi.yml
- filename: exgo-io-me-api-openapi.yml
  format: yaml
  label: EX & GO Me API
  slug: exgo-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-me-api-openapi.yml
- filename: exgo-io-partner-api-openapi.yml
  format: yaml
  label: EX & GO Partner API
  slug: exgo-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-partner-api-openapi.yml
- filename: exgo-io-suggest-api-openapi.yml
  format: yaml
  label: EX & GO Suggest API
  slug: exgo-io-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-suggest-api-openapi.yml
authorization_urls: []
description: ''
docs: https://exgo.io/ai-connector.html
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: EX & GO Scopes
name_suffix: OAuth Scopes
note: Scope names are listed in scopes_supported of both served OAuth metadata documents; the provider publishes no per-scope descriptions.
oauth_evidence: true
overview: 'EX & GO publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EX & GO API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EX & GO
provider_slug: exgo-io
schemes: []
scope_count: 3
scope_names:
- listings:read
- listings:write
- partner:read
scopes:
- description: ''
  flows: []
  scope: listings:read
- description: ''
  flows: []
  scope: listings:write
- description: ''
  flows: []
  scope: partner:read
slug: exgo-io-scopes
source_filename: exgo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://exgo.io/.well-known/oauth-protected-resource\n- https://exgo.io/.well-known/oauth-authorization-server\ndocs: https://exgo.io/ai-connector.html\napplies_to: MCP server https://exgo.io/mcp (the REST API uses a personal Bearer API token, no scopes declared in the OpenAPI)\nscopes:\n- name: listings:read\n  description: null\n- name: listings:write\n  description: null\n- name: partner:read\n  description: null\nnote: Scope names are listed in scopes_supported of both served OAuth metadata documents; the provider publishes no per-scope descriptions.\n"
source_yaml_url: https://artifacts.apis.io/exgo-io/scopes/exgo-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Classifieds
- Marketplace
- E-Commerce
- Listings
- MCP
- Ukraine
- Europe
token_bound: false
token_urls: []
---
