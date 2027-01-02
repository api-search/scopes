---
api_specs:
- filename: stalkchain-com-account-status-api-openapi.yml
  format: yaml
  label: StalkChain Account & status API
  slug: stalkchain-com-account-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-account-status-api-openapi.yml
- filename: stalkchain-com-agent-wallet-api-openapi.yml
  format: yaml
  label: StalkChain Agent wallet API
  slug: stalkchain-com-agent-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-agent-wallet-api-openapi.yml
- filename: stalkchain-com-alerts-api-openapi.yml
  format: yaml
  label: StalkChain Alerts API
  slug: stalkchain-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-alerts-api-openapi.yml
- filename: stalkchain-com-catalog-api-openapi.yml
  format: yaml
  label: StalkChain Catalog API
  slug: stalkchain-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-catalog-api-openapi.yml
- filename: stalkchain-com-cross-chain-api-openapi.yml
  format: yaml
  label: StalkChain Cross Chain API
  slug: stalkchain-com-cross-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-cross-chain-api-openapi.yml
- filename: stalkchain-com-defi-api-openapi.yml
  format: yaml
  label: StalkChain De Fi API
  slug: stalkchain-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-defi-api-openapi.yml
- filename: stalkchain-com-leaderboards-boards-api-openapi.yml
  format: yaml
  label: StalkChain Leaderboards & boards API
  slug: stalkchain-com-leaderboards-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-leaderboards-boards-api-openapi.yml
- filename: stalkchain-com-live-activity-api-openapi.yml
  format: yaml
  label: StalkChain Live activity API
  slug: stalkchain-com-live-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-live-activity-api-openapi.yml
- filename: stalkchain-com-me-api-openapi.yml
  format: yaml
  label: StalkChain Me API
  slug: stalkchain-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-me-api-openapi.yml
- filename: stalkchain-com-perps-api-openapi.yml
  format: yaml
  label: StalkChain Perps API
  slug: stalkchain-com-perps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-perps-api-openapi.yml
- filename: stalkchain-com-quote-api-openapi.yml
  format: yaml
  label: StalkChain Quote API
  slug: stalkchain-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-quote-api-openapi.yml
- filename: stalkchain-com-solana-on-chain-api-openapi.yml
  format: yaml
  label: StalkChain Solana on-chain API
  slug: stalkchain-com-solana-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-solana-on-chain-api-openapi.yml
- filename: stalkchain-com-stonkfun-launchpad-api-openapi.yml
  format: yaml
  label: StalkChain StonkFun launchpad API
  slug: stalkchain-com-stonkfun-launchpad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-stonkfun-launchpad-api-openapi.yml
- filename: stalkchain-com-theses-api-openapi.yml
  format: yaml
  label: StalkChain Theses API
  slug: stalkchain-com-theses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-theses-api-openapi.yml
- filename: stalkchain-com-tokens-api-openapi.yml
  format: yaml
  label: StalkChain Tokens API
  slug: stalkchain-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-tokens-api-openapi.yml
- filename: stalkchain-com-tools-api-openapi.yml
  format: yaml
  label: StalkChain Tools API
  slug: stalkchain-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-tools-api-openapi.yml
- filename: stalkchain-com-traders-api-openapi.yml
  format: yaml
  label: StalkChain Traders API
  slug: stalkchain-com-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-traders-api-openapi.yml
- filename: stalkchain-com-trades-api-openapi.yml
  format: yaml
  label: StalkChain Trades API
  slug: stalkchain-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-trades-api-openapi.yml
authorization_urls: []
description: ''
docs: https://data.stalkchain.com/auth.md
flows:
- authorization_code
- refresh_token
kind: oauth-scopes
layout: scope
method: probed
name: StalkChain Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'StalkChain publishes 1 OAuth 2.0 scope via the authorization_code and refresh_token flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the StalkChain API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: StalkChain
provider_slug: stalkchain-com
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: The only scope advertised; access to StalkChain Data tools over MCP and /api/v1. No finer read/trade split is published.
  flows: []
  scope: mcp
slug: stalkchain-com-scopes
source_filename: stalkchain-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://data.stalkchain.com/.well-known/oauth-authorization-server\ndocs: https://data.stalkchain.com/auth.md\nflows:\n- authorization_code\n- refresh_token\nscopes:\n- name: mcp\n  description: The only scope advertised; access to StalkChain Data tools over MCP and /api/v1. No finer read/trade\n    split is published.\n"
source_yaml_url: https://artifacts.apis.io/stalkchain-com/scopes/stalkchain-com-scopes.yml
summary_line: 1 scope · authorization_code/refresh_token
tags:
- Company
- Cryptocurrency
- Data
- Artificial Intelligence
- Blockchain
- Analytics
token_bound: false
token_urls: []
---
