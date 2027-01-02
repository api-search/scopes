---
api_specs:
- filename: spectral-finance-consumption-chat-completions-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Chat Completions API'
  slug: spectral-finance-consumption-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-chat-completions-api-openapi.yml
- filename: spectral-finance-consumption-messages-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Messages API'
  slug: spectral-finance-consumption-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-messages-api-openapi.yml
- filename: spectral-finance-consumption-models-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Models API'
  slug: spectral-finance-consumption-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-models-api-openapi.yml
- filename: spectral-finance-consumption-responses-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Responses API'
  slug: spectral-finance-consumption-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-responses-api-openapi.yml
- filename: spectral-finance-consumption-usage-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Usage API'
  slug: spectral-finance-consumption-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-usage-api-openapi.yml
- filename: spectral-finance-platform-credentials-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Platform: Credentials API'
  slug: spectral-finance-platform-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-platform-credentials-api-openapi.yml
- filename: spectral-finance-platform-oauth-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Platform: OAuth API'
  slug: spectral-finance-platform-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-platform-oauth-api-openapi.yml
- filename: spectral-finance-trading-accounts-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Accounts API'
  slug: spectral-finance-trading-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-accounts-api-openapi.yml
- filename: spectral-finance-trading-instruments-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Instruments API'
  slug: spectral-finance-trading-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-instruments-api-openapi.yml
- filename: spectral-finance-trading-markets-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Markets API'
  slug: spectral-finance-trading-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-markets-api-openapi.yml
- filename: spectral-finance-trading-orders-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Orders API'
  slug: spectral-finance-trading-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-orders-api-openapi.yml
- filename: spectral-finance-trading-trades-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Trades API'
  slug: spectral-finance-trading-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-trades-api-openapi.yml
- filename: spectral-finance-trading-transfers-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Transfers API'
  slug: spectral-finance-trading-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-transfers-api-openapi.yml
authorization_urls: []
description: ''
docs: https://thegrid.ai/docs/api-reference/platform-api
flows:
- x-deviceAuthorization
kind: oauth-scopes
layout: scope
method: searched
name: Spectral Labs Scopes
name_suffix: OAuth Scopes
note: Named least-privilege scopes; every key endpoint, including list and show, requires keys:manage (there is no read-only key scope), per the Platform API docs.
oauth_evidence: true
overview: 'Spectral Labs publishes 7 OAuth 2.0 scopes via the x-deviceAuthorization flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Spectral Labs API on a user''s behalf.


  Tokens are issued from https://platform.api.thegrid.ai/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Spectral Labs
provider_slug: spectral-finance
schemes:
- description: 'OAuth 2.0 access token for the Platform API, obtained with the device authorization grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)).


    Send it as `Authorization: Bearer grid_at_...`. Access tokens last about an hour; refresh with `grant_type=refresh_token`. Revoke either token type at `POST /oauth/revoke` ([RFC 7009](https://www.rfc-editor.org/rfc/rfc7009)).


    Scopes are named and least-privilege: request only the ones an integration needs. Each operation below lists the scope it requires. The live catalog of scopes a given client may request is `GET /oauth/scopes?client_id=...`.


    Discovery: [authorization server metadata](https://thegrid.ai/.well-known/oauth-authorization-server) (RFC 8414) and [protected resource metadata](https://thegrid.ai/.well-known/oauth-protected-resource) (RFC 9728).


    The Consumption API does **not** accept OAuth access tokens. Use one to mint a consumption API key at `POST /api-keys`, then send that key as the bearer token for inference.'
  flows:
  - flow: x-deviceAuthorization
    tokenUrl: https://platform.api.thegrid.ai/v1/oauth/token
  name: oauth2
  source: openapi/spectral-finance-the-grid-openapi.yml
scope_count: 7
scope_names:
- account:read
- account:write
- keys:manage
- supply:read
- supply:write
- trade:read
- trade:write
scopes:
- description: Read account profile, balances, and related account data.
  flows:
  - x-deviceAuthorization
  scope: account:read
- description: Update account settings and perform account mutations.
  flows:
  - x-deviceAuthorization
  scope: account:write
- description: Create, list, and revoke consumption API keys and trading signing keys via the Exchange API.
  flows:
  - x-deviceAuthorization
  scope: keys:manage
- description: Read supply issuance, balances, and supply account data.
  flows:
  - x-deviceAuthorization
  scope: supply:read
- description: Issue supply, transfer supply, and perform supply mutations.
  flows:
  - x-deviceAuthorization
  scope: supply:write
- description: Read orders, trades, positions, and trading history.
  flows:
  - x-deviceAuthorization
  scope: trade:read
- description: Place, amend, and cancel orders and perform trading mutations.
  flows:
  - x-deviceAuthorization
  scope: trade:write
slug: spectral-finance-scopes
source_filename: spectral-finance-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://thegrid.ai/docs/api-reference/platform-api\nschemes:\n- name: oauth2\n  source: openapi/spectral-finance-the-grid-openapi.yml\n  flows:\n  - flow: x-deviceAuthorization\n    tokenUrl: https://platform.api.thegrid.ai/v1/oauth/token\n  description: 'OAuth 2.0 access token for the Platform API, obtained with the device authorization grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)).\n\n\n    Send it as `Authorization: Bearer grid_at_...`. Access tokens last about an hour; refresh with `grant_type=refresh_token`. Revoke either token type at `POST /oauth/revoke` ([RFC 7009](https://www.rfc-editor.org/rfc/rfc7009)).\n\n\n    Scopes are named and least-privilege: request only the ones an integration needs. Each operation below lists the scope it requires. The live catalog of scopes a given client may request is `GET /oauth/scopes?client_id=...`.\n\n\n    Discovery: [authorization server metadata](https://thegrid.ai/.well-known/oauth-authorization-server)\
  \ (RFC 8414) and [protected resource metadata](https://thegrid.ai/.well-known/oauth-protected-resource) (RFC 9728).\n\n\n    The Consumption API does **not** accept OAuth access tokens. Use one to mint a consumption API key at `POST /api-keys`, then send that key as the bearer token for inference.'\nscopes:\n- scope: account:read\n  description: Read account profile, balances, and related account data.\n  flows:\n  - x-deviceAuthorization\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\n- scope: account:write\n  description: Update account settings and perform account mutations.\n  flows:\n  - x-deviceAuthorization\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\n- scope: keys:manage\n  description: Create, list, and revoke consumption API keys and trading signing keys via the Exchange API.\n  flows:\n  - x-deviceAuthorization\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\n- scope: supply:read\n  description: Read supply issuance, balances,\
  \ and supply account data.\n  flows:\n  - x-deviceAuthorization\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\n- scope: supply:write\n  description: Issue supply, transfer supply, and perform supply mutations.\n  flows:\n  - x-deviceAuthorization\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\n- scope: trade:read\n  description: Read orders, trades, positions, and trading history.\n  flows:\n  - x-deviceAuthorization\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\n- scope: trade:write\n  description: Place, amend, and cancel orders and perform trading mutations.\n  flows:\n  - x-deviceAuthorization\n  sources:\n  - openapi/spectral-finance-the-grid-openapi.yml\ndocs: https://thegrid.ai/docs/api-reference/platform-api\nscope_catalog_endpoint: GET https://platform.api.thegrid.ai/v1/oauth/scopes?client_id=...\nnote: Named least-privilege scopes; every key endpoint, including list and show, requires keys:manage (there is no read-only key scope),\
  \ per the Platform API docs.\n"
source_yaml_url: https://artifacts.apis.io/spectral-finance/scopes/spectral-finance-scopes.yml
summary_line: 7 scopes · x-deviceAuthorization
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Marketplace
- Trading
- OpenAI-Compatible
- MCP
- Agents
- Web3
token_bound: false
token_urls:
- https://platform.api.thegrid.ai/v1/oauth/token
---
