---
api_specs:
- filename: coinbeacon-io-candles-and-quotes-api-openapi.yml
  format: yaml
  label: CoinBeacon Candles and quotes API
  slug: coinbeacon-io-candles-and-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-candles-and-quotes-api-openapi.yml
- filename: coinbeacon-io-funding-api-openapi.yml
  format: yaml
  label: CoinBeacon Funding API
  slug: coinbeacon-io-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-funding-api-openapi.yml
- filename: coinbeacon-io-indicator-history-api-openapi.yml
  format: yaml
  label: CoinBeacon Indicator History API
  slug: coinbeacon-io-indicator-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-indicator-history-api-openapi.yml
- filename: coinbeacon-io-liquidations-api-openapi.yml
  format: yaml
  label: CoinBeacon Liquidations API
  slug: coinbeacon-io-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-liquidations-api-openapi.yml
- filename: coinbeacon-io-market-api-openapi.yml
  format: yaml
  label: CoinBeacon Market API
  slug: coinbeacon-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-market-api-openapi.yml
- filename: coinbeacon-io-market-cap-api-openapi.yml
  format: yaml
  label: CoinBeacon Market cap API
  slug: coinbeacon-io-market-cap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-market-cap-api-openapi.yml
- filename: coinbeacon-io-open-interest-api-openapi.yml
  format: yaml
  label: CoinBeacon Open interest API
  slug: coinbeacon-io-open-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-open-interest-api-openapi.yml
- filename: coinbeacon-io-price-action-api-openapi.yml
  format: yaml
  label: CoinBeacon Price action API
  slug: coinbeacon-io-price-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-price-action-api-openapi.yml
- filename: coinbeacon-io-reference-data-api-openapi.yml
  format: yaml
  label: CoinBeacon Reference data API
  slug: coinbeacon-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-reference-data-api-openapi.yml
- filename: coinbeacon-io-screener-api-openapi.yml
  format: yaml
  label: CoinBeacon Screener API
  slug: coinbeacon-io-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-screener-api-openapi.yml
- filename: coinbeacon-io-smart-setups-api-openapi.yml
  format: yaml
  label: CoinBeacon Smart Setups API
  slug: coinbeacon-io-smart-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-smart-setups-api-openapi.yml
- filename: coinbeacon-io-trend-scanner-api-openapi.yml
  format: yaml
  label: CoinBeacon Trend Scanner API
  slug: coinbeacon-io-trend-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-trend-scanner-api-openapi.yml
authorization_urls:
- https://api.coinbeacon.io/oauth/authorize
description: ''
docs: https://coinbeacon.io/docs/mcp
flows:
- authorization_code
kind: oauth-scopes
layout: scope
method: probed
name: CoinBeacon Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CoinBeacon publishes 4 OAuth 2.0 scopes via the authorization_code flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the CoinBeacon API on a user''s behalf.


  Tokens are issued from https://api.coinbeacon.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CoinBeacon
provider_slug: coinbeacon-io
schemes: []
scope_count: 4
scope_names:
- market:read
- account:read
- alerts:write
- offline_access
scopes:
- description: Read market data (per protected-resource metadata).
  flows: []
  scope: market:read
- description: 'Docs: "See your alerts and watchlists" consent on Allow.'
  flows: []
  scope: account:read
- description: 'Docs: "Set and pause alerts" consent on Allow.'
  flows: []
  scope: alerts:write
- description: Refresh tokens (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: coinbeacon-io-scopes
source_filename: coinbeacon-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: CoinBeacon OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://api.coinbeacon.io/.well-known/oauth-authorization-server\ndocs: https://coinbeacon.io/docs/mcp\napplies_to: MCP server (https://api.coinbeacon.io/mcp); the REST API uses API keys\nscopes:\n- name: market:read\n  description: Read market data (per protected-resource metadata).\n- name: account:read\n  description: 'Docs: \"See your alerts and watchlists\" consent on Allow.'\n- name: alerts:write\n  description: 'Docs: \"Set and pause alerts\" consent on Allow.'\n- name: offline_access\n  description: Refresh tokens (grant_types_supported includes refresh_token).\nflows:\n  authorization_code:\n    authorizationUrl: https://api.coinbeacon.io/oauth/authorize\n    tokenUrl: https://api.coinbeacon.io/oauth/token\n    pkce: S256\n"
source_yaml_url: https://artifacts.apis.io/coinbeacon-io/scopes/coinbeacon-io-scopes.yml
summary_line: 4 scopes · authorization_code
tags:
- Company
- Cryptocurrency
- Market Data
- Funding Rates
- Liquidations
- Open Interest
- Alerts
- MCP
- Trading Tools
token_bound: false
token_urls:
- https://api.coinbeacon.io/oauth/token
---
