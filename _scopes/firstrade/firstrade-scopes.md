---
api_specs:
- filename: firstrade-plaid-api-openapi.yml
  format: yaml
  label: Firstrade Plaid API
  slug: firstrade-plaid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firstrade/openapi/firstrade-plaid-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Firstrade Securities Inc. Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Firstrade Securities Inc. publishes 11 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Firstrade Securities Inc. API on a user''s behalf.


  Tokens are issued from https://api.plaid.com/oauth2/apiv2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Firstrade Securities Inc.
provider_slug: firstrade
schemes:
- description: The Plaid API supports client credentials, authorization code, and custom delegation flows.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.plaid.com/oauth2/apiv2/token
  name: oauth2
  source: openapi/firstrade-plaid-api-openapi.yml
scope_count: 11
scope_names:
- accounts:read
- auth:read
- cra:read
- identity:read
- issues:read
- issues:write
- item:read
- item:write
- link:write
- transactions:read
- user:write
scopes:
- description: Read account data.
  flows:
  - clientCredentials
  scope: accounts:read
- description: Read Auth data.
  flows:
  - clientCredentials
  scope: auth:read
- description: Read CRA report data.
  flows:
  - clientCredentials
  scope: cra:read
- description: Read Identity data.
  flows:
  - clientCredentials
  scope: identity:read
- description: Read institution issue data.
  flows:
  - clientCredentials
  scope: issues:read
- description: Manage institution issue subscriptions.
  flows:
  - clientCredentials
  scope: issues:write
- description: Read Item data.
  flows:
  - clientCredentials
  scope: item:read
- description: Exchange a public token for an access token.
  flows:
  - clientCredentials
  scope: item:write
- description: Create Link tokens.
  flows:
  - clientCredentials
  scope: link:write
- description: Read Transactions data.
  flows:
  - clientCredentials
  scope: transactions:read
- description: Write user data.
  flows:
  - clientCredentials
  scope: user:write
slug: firstrade-scopes
source_filename: firstrade-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: derived\nsource: openapi/firstrade-plaid-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/firstrade-plaid-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.plaid.com/oauth2/apiv2/token\n  description: The Plaid API supports client credentials, authorization code, and custom delegation\n    flows.\nscopes:\n- scope: accounts:read\n  description: Read account data.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: auth:read\n  description: Read Auth data.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: cra:read\n  description: Read CRA report data.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: identity:read\n  description: Read Identity data.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: issues:read\n\
  \  description: Read institution issue data.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: issues:write\n  description: Manage institution issue subscriptions.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: item:read\n  description: Read Item data.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: item:write\n  description: Exchange a public token for an access token.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: link:write\n  description: Create Link tokens.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: transactions:read\n  description: Read Transactions data.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n- scope: user:write\n  description: Write user data.\n  flows:\n  - clientCredentials\n\
  \  sources:\n  - openapi/firstrade-plaid-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/firstrade/scopes/firstrade-scopes.yml
summary_line: 11 scopes · clientCredentials
tags:
- Brokerage
- Commission-Free Trading
- Stocks
- ETFs
- Options
- Mutual Funds
- Fixed Income
- Retirement
- IRA
- Investing
- Finance
- Open Banking
- Financial Services
token_bound: false
token_urls:
- https://api.plaid.com/oauth2/apiv2/token
---
