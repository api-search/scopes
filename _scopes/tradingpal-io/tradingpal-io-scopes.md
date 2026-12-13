---
api_specs:
- filename: tradingpal-io-account-api-openapi.yml
  format: yaml
  label: TradingPal Account API
  slug: tradingpal-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-account-api-openapi.yml
- filename: tradingpal-io-demo-api-openapi.yml
  format: yaml
  label: TradingPal Demo API
  slug: tradingpal-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-demo-api-openapi.yml
- filename: tradingpal-io-docs-api-openapi.yml
  format: yaml
  label: TradingPal Docs API
  slug: tradingpal-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-docs-api-openapi.yml
- filename: tradingpal-io-families-api-openapi.yml
  format: yaml
  label: TradingPal Families API
  slug: tradingpal-io-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-families-api-openapi.yml
- filename: tradingpal-io-keys-api-openapi.yml
  format: yaml
  label: TradingPal Keys API
  slug: tradingpal-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-keys-api-openapi.yml
- filename: tradingpal-io-patterns-api-openapi.yml
  format: yaml
  label: TradingPal Patterns API
  slug: tradingpal-io-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-patterns-api-openapi.yml
- filename: tradingpal-io-scan-api-openapi.yml
  format: yaml
  label: TradingPal Scan API
  slug: tradingpal-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-scan-api-openapi.yml
- filename: tradingpal-io-tickers-api-openapi.yml
  format: yaml
  label: TradingPal Tickers API
  slug: tradingpal-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-tickers-api-openapi.yml
authorization_urls:
- https://api.tradingpal.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: TradingPal Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'TradingPal publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the TradingPal API on a user''s behalf.


  Tokens are issued from https://api.tradingpal.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TradingPal
provider_slug: tradingpal-io
schemes:
- description: 'The sign-in flow MCP hosts run (OAuth 2.1 with PKCE and dynamic client registration): the host opens the browser, the user approves, and the grant is a key named after the host on the keys page. The access token goes in the same Authorization header. Metadata at https://api.tradingpal.io/.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://api.tradingpal.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.tradingpal.io/oauth/token
  name: OAuth2
  source: openapi/tradingpal-io-openapi.json
scope_count: 1
scope_names:
- patterns
scopes:
- description: 'Everything the account''s key can do: read setups, history, records and charts, and change tracked tickers.'
  flows:
  - authorizationCode
  scope: patterns
slug: tradingpal-io-scopes
source_filename: tradingpal-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tradingpal-io-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/tradingpal-io-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.tradingpal.io/oauth/authorize\n    tokenUrl: https://api.tradingpal.io/oauth/token\n  description: 'The sign-in flow MCP hosts run (OAuth 2.1 with PKCE and dynamic client registration):\n    the host opens the browser, the user approves, and the grant is a key named after the host\n    on the keys page. The access token goes in the same Authorization header. Metadata at https://api.tradingpal.io/.well-known/oauth-authorization-server.'\nscopes:\n- scope: patterns\n  description: 'Everything the account''s key can do: read setups, history, records and charts,\n    and change tracked tickers.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tradingpal-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tradingpal-io/scopes/tradingpal-io-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Finance
- Stock Market
- Cryptocurrency
- Trading Tools
- Breakout Scanner
token_bound: false
token_urls:
- https://api.tradingpal.io/oauth/token
---
