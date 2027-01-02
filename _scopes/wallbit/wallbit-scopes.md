---
api_specs:
- filename: wallbit-account-details-api-openapi.yml
  format: yaml
  label: Wallbit Account Details API
  slug: wallbit-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-account-details-api-openapi.yml
- filename: wallbit-api-key-api-openapi.yml
  format: yaml
  label: Wallbit API Key API
  slug: wallbit-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-api-key-api-openapi.yml
- filename: wallbit-assets-api-openapi.yml
  format: yaml
  label: Wallbit Assets API
  slug: wallbit-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-assets-api-openapi.yml
- filename: wallbit-balance-api-openapi.yml
  format: yaml
  label: Wallbit Balance API
  slug: wallbit-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-balance-api-openapi.yml
- filename: wallbit-cards-api-openapi.yml
  format: yaml
  label: Wallbit Cards API
  slug: wallbit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-cards-api-openapi.yml
- filename: wallbit-fees-api-openapi.yml
  format: yaml
  label: Wallbit Fees API
  slug: wallbit-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-fees-api-openapi.yml
- filename: wallbit-operations-api-openapi.yml
  format: yaml
  label: Wallbit Operations API
  slug: wallbit-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-operations-api-openapi.yml
- filename: wallbit-rates-api-openapi.yml
  format: yaml
  label: Wallbit Rates API
  slug: wallbit-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-rates-api-openapi.yml
- filename: wallbit-trades-api-openapi.yml
  format: yaml
  label: Wallbit Trades API
  slug: wallbit-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-trades-api-openapi.yml
- filename: wallbit-transactions-api-openapi.yml
  format: yaml
  label: Wallbit Transactions API
  slug: wallbit-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-transactions-api-openapi.yml
- filename: wallbit-wallets-api-openapi.yml
  format: yaml
  label: Wallbit Wallets API
  slug: wallbit-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-wallets-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developer.wallbit.io/docs/api-reference/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Wallbit Scopes
name_suffix: OAuth Scopes
note: The REST API uses API-key permissions the docs call scopes (revokeApiKey "does not require the read or trade scopes"); OAuth with mcp:use is advertised for the MCP surface only.
oauth_evidence: true
overview: 'Wallbit publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wallbit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wallbit
provider_slug: wallbit
schemes: []
scope_count: 3
scope_names:
- read
- trade
- mcp:use
scopes:
- description: Query balances, transactions, assets, wallets, account details, exchange rates (GET /api/public/v1/rates), and fee configuration (POST /api/public/v1/fees)
  flows: []
  scope: read
- description: Execute buy and sell orders for stocks
  flows: []
  scope: trade
- description: Only scope advertised by the api.wallbit.io OAuth authorization server and protected-resource metadata; no description is published.
  flows: []
  scope: mcp:use
slug: wallbit-scopes
source_filename: wallbit-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer.wallbit.io/docs/api-reference/authentication\ndocs: https://developer.wallbit.io/docs/api-reference/authentication\nscopes:\n- name: read\n  scheme: X-API-Key permission\n  description: Query balances, transactions, assets, wallets, account details, exchange rates (GET /api/public/v1/rates), and fee configuration (POST /api/public/v1/fees)\n  source: https://developer.wallbit.io/docs/api-reference/authentication\n- name: trade\n  scheme: X-API-Key permission\n  description: Execute buy and sell orders for stocks\n  source: https://developer.wallbit.io/docs/api-reference/authentication\n- name: mcp:use\n  scheme: oauth2 (MCP)\n  description: Only scope advertised by the api.wallbit.io OAuth authorization server and protected-resource metadata; no description is published.\n  source: https://api.wallbit.io/.well-known/oauth-authorization-server\nnote: The REST API uses API-key permissions the docs call scopes\
  \ (revokeApiKey \"does not require the read or trade scopes\"); OAuth with mcp:use is advertised for the MCP surface only.\n"
source_yaml_url: https://artifacts.apis.io/wallbit/scopes/wallbit-scopes.yml
summary_line: 3 scopes
tags:
- Banking
- Neobank
- Fintech
- Investing
- Trading
- Stocks
- Payments
- Cards
- Cryptocurrency
- Agents
token_bound: false
token_urls: []
---
