---
api_specs:
- filename: hashiq-io-called-it-api-openapi.yml
  format: yaml
  label: HashIQ Called It API
  slug: hashiq-io-called-it-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-called-it-api-openapi.yml
- filename: hashiq-io-explain-api-openapi.yml
  format: yaml
  label: HashIQ Explain API
  slug: hashiq-io-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-explain-api-openapi.yml
- filename: hashiq-io-lookup-api-openapi.yml
  format: yaml
  label: HashIQ Lookup API
  slug: hashiq-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-lookup-api-openapi.yml
- filename: hashiq-io-mcp-api-openapi.yml
  format: yaml
  label: HashIQ MCP API
  slug: hashiq-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-mcp-api-openapi.yml
- filename: hashiq-io-me-api-openapi.yml
  format: yaml
  label: HashIQ Me API
  slug: hashiq-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-me-api-openapi.yml
- filename: hashiq-io-products-api-openapi.yml
  format: yaml
  label: HashIQ Products API
  slug: hashiq-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-products-api-openapi.yml
- filename: hashiq-io-radar-api-openapi.yml
  format: yaml
  label: HashIQ Radar API
  slug: hashiq-io-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-radar-api-openapi.yml
- filename: hashiq-io-score-api-openapi.yml
  format: yaml
  label: HashIQ Score API
  slug: hashiq-io-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-score-api-openapi.yml
- filename: hashiq-io-shop-api-openapi.yml
  format: yaml
  label: HashIQ Shop API
  slug: hashiq-io-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-shop-api-openapi.yml
- filename: hashiq-io-top-api-openapi.yml
  format: yaml
  label: HashIQ Top API
  slug: hashiq-io-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-top-api-openapi.yml
- filename: hashiq-io-verdict-api-openapi.yml
  format: yaml
  label: HashIQ Verdict API
  slug: hashiq-io-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-verdict-api-openapi.yml
- filename: hashiq-io-watchlist-api-openapi.yml
  format: yaml
  label: HashIQ Watchlist API
  slug: hashiq-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-watchlist-api-openapi.yml
authorization_urls:
- https://hashiq.io/oauth/authorize
description: ''
docs: https://hashiq.io/llms-full.txt
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: HashIQ Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'HashIQ publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the HashIQ API on a user''s behalf.


  Tokens are issued from https://hashiq.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HashIQ
provider_slug: hashiq-io
schemes:
- description: 'For apps acting for a user: PKCE (S256) is required; clients register at the registration endpoint (RFC 7591).'
  flows:
  - authorizationUrl: https://hashiq.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://hashiq.io/oauth/token
  name: oauth
  source: openapi/hashiq-io-openapi.yml
scope_count: 2
scope_names:
- hashiq
- offline_access
scopes:
- description: Use HashIQ for the user and spend their API credits
  flows:
  - authorizationCode
  scope: hashiq
- description: Listed in scopes_supported of the authorization server metadata (refresh_token grant supported); not declared in the OpenAPI.
  flows: []
  scope: offline_access
slug: hashiq-io-scopes
source_filename: hashiq-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hashiq.io/.well-known/oauth-authorization-server\nschemes:\n- name: oauth\n  source: openapi/hashiq-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://hashiq.io/oauth/authorize\n    tokenUrl: https://hashiq.io/oauth/token\n  description: 'For apps acting for a user: PKCE (S256) is required; clients register at the registration endpoint (RFC 7591).'\nscopes:\n- scope: hashiq\n  description: Use HashIQ for the user and spend their API credits\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/hashiq-io-openapi.yml\n- scope: offline_access\n  description: Listed in scopes_supported of the authorization server metadata (refresh_token grant supported); not declared in the OpenAPI.\n  source: https://hashiq.io/.well-known/oauth-authorization-server\ndocs: https://hashiq.io/llms-full.txt\n"
source_yaml_url: https://artifacts.apis.io/hashiq-io/scopes/hashiq-io-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- TikTok Shop
- E-Commerce
- Affiliate Marketing
- Product Research
- Creator Economy
- Analytics
- MCP
token_bound: false
token_urls:
- https://hashiq.io/oauth/token
---
