---
api_specs:
- filename: aperiodic-io-live-feed-asyncapi.yml
  format: yaml
  label: Aperiodic Live Feed
  slug: aperiodic-live-feed
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/aperiodic-io/asyncapi/aperiodic-io-live-feed-asyncapi.yml
- filename: aperiodic-io-derivatives-api-openapi.yml
  format: yaml
  label: Aperiodic Derivatives API
  slug: aperiodic-io-derivatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-derivatives-api-openapi.yml
- filename: aperiodic-io-indices-api-openapi.yml
  format: yaml
  label: Aperiodic Indices API
  slug: aperiodic-io-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-indices-api-openapi.yml
- filename: aperiodic-io-l1-top-of-book-api-openapi.yml
  format: yaml
  label: Aperiodic L1 (Top of Book) API
  slug: aperiodic-io-l1-top-of-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-l1-top-of-book-api-openapi.yml
- filename: aperiodic-io-l2-order-book-api-openapi.yml
  format: yaml
  label: Aperiodic L2 (Order Book) API
  slug: aperiodic-io-l2-order-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-l2-order-book-api-openapi.yml
- filename: aperiodic-io-market-data-api-openapi.yml
  format: yaml
  label: Aperiodic Market Data API
  slug: aperiodic-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-market-data-api-openapi.yml
- filename: aperiodic-io-metadata-api-openapi.yml
  format: yaml
  label: Aperiodic Metadata API
  slug: aperiodic-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-metadata-api-openapi.yml
- filename: aperiodic-io-trades-api-openapi.yml
  format: yaml
  label: Aperiodic Trades API
  slug: aperiodic-io-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-trades-api-openapi.yml
authorization_urls: []
description: ''
docs: https://aperiodic.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Aperiodic Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Aperiodic publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Aperiodic API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Aperiodic
provider_slug: aperiodic-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- offline_access
scopes:
- description: Read access to the Aperiodic MCP server (scopes_supported on the protected resource).
  flows: []
  scope: mcp:read
- description: Refresh-token issuance (scopes_supported on the authorization server).
  flows: []
  scope: offline_access
slug: aperiodic-io-scopes
source_filename: aperiodic-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aperiodic.io/.well-known/oauth-authorization-server; https://aperiodic.io/.well-known/oauth-protected-resource\ndocs: https://aperiodic.io/mcp\napplies_to: MCP server OAuth sign-in (the REST API uses X-API-KEY)\nscopes:\n- name: mcp:read\n  description: Read access to the Aperiodic MCP server (scopes_supported on the protected resource).\n- name: offline_access\n  description: Refresh-token issuance (scopes_supported on the authorization server).\n"
source_yaml_url: https://artifacts.apis.io/aperiodic-io/scopes/aperiodic-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Market Data
- Cryptocurrency
- Tokenized Assets
- Derivatives
- Market Microstructure
- Financial Data
- MCP
token_bound: false
token_urls: []
---
