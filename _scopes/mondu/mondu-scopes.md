---
api_specs:
- filename: mondu-buyers-api-openapi.yml
  format: yaml
  label: Mondu Buyers API
  slug: mondu-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-buyers-api-openapi.yml
- filename: mondu-factoring-api-openapi.yml
  format: yaml
  label: Mondu Factoring API
  slug: mondu-factoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-factoring-api-openapi.yml
- filename: mondu-invoices-api-openapi.yml
  format: yaml
  label: Mondu Invoices API
  slug: mondu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-invoices-api-openapi.yml
- filename: mondu-orders-api-openapi.yml
  format: yaml
  label: Mondu Orders API
  slug: mondu-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-orders-api-openapi.yml
- filename: mondu-payouts-api-openapi.yml
  format: yaml
  label: Mondu Payouts API
  slug: mondu-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-payouts-api-openapi.yml
- filename: mondu-sellers-api-openapi.yml
  format: yaml
  label: Mondu Sellers API
  slug: mondu-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-sellers-api-openapi.yml
- filename: mondu-trade-account-api-openapi.yml
  format: yaml
  label: Mondu Trade account API
  slug: mondu-trade-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-trade-account-api-openapi.yml
- filename: mondu-webhooks-api-openapi.yml
  format: yaml
  label: Mondu Webhooks API
  slug: mondu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mondu/openapi/mondu-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Mondu Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Mondu uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from /api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mondu
provider_slug: mondu
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: /api/v1/oauth/token
  name: oAuth2ClientCredentials
  source: openapi/mondu-api-v1-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: mondu-scopes
source_filename: mondu-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: none\nsource: openapi/mondu-api-v1-api-openapi.yml\nschemes:\n- name: oAuth2ClientCredentials\n  source: openapi/mondu-api-v1-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /api/v1/oauth/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/mondu/scopes/mondu-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
token_bound: false
token_urls:
- /api/v1/oauth/token
---
