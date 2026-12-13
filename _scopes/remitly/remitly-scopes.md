---
api_specs:
- filename: remitly-payouts-openapi-generated.yml
  format: yaml
  label: Remitly Payouts API Payee accounts A Remitly account for each payee. Payees register for API
  slug: payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitly/openapi/_ae-authored/remitly-payouts-openapi-generated.yml
- filename: remitly-transfers-openapi-generated.yml
  format: yaml
  label: Remitly Transfers API Direct transfers Cross-border sending inside your product. You col API
  slug: transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitly/openapi/_ae-authored/remitly-transfers-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Remitly Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Remitly uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from {host}/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Remitly
provider_slug: remitly
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: '{host}/oauth/token'
  name: OAuth2_Client_Credentials
  source: openapi/remitly-openapi-generated.yml
- flows:
  - flow: clientCredentials
    tokenUrl: '{host}/oauth/token'
  name: OAuth2_Client_Credentials
  source: openapi/remitly-payouts-openapi-generated.yml
- flows:
  - flow: clientCredentials
    tokenUrl: '{host}/oauth/token'
  name: OAuth2_Client_Credentials
  source: openapi/remitly-transfers-openapi-generated.yml
scope_count: 0
scope_names: []
scopes: []
slug: remitly-scopes
source_filename: remitly-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: none\nsource: openapi/remitly-openapi-generated.yml, openapi/remitly-payouts-openapi-generated.yml,\n  openapi/remitly-transfers-openapi-generated.yml\nschemes:\n- name: OAuth2_Client_Credentials\n  source: openapi/remitly-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: '{host}/oauth/token'\n- name: OAuth2_Client_Credentials\n  source: openapi/remitly-payouts-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: '{host}/oauth/token'\n- name: OAuth2_Client_Credentials\n  source: openapi/remitly-transfers-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: '{host}/oauth/token'\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/remitly/scopes/remitly-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Fintech
- Money Transfer
- Remittances
- Cross-Border Payments
- Payments
- Financial Services
token_bound: false
token_urls:
- '{host}/oauth/token'
---
