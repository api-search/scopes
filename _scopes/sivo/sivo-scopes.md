---
api_specs:
- filename: sivo-accounts-api-openapi.yml
  format: yaml
  label: Sivo Accounts API
  slug: sivo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-accounts-api-openapi.yml
- filename: sivo-api-authentication-api-openapi.yml
  format: yaml
  label: Sivo API authentication API
  slug: sivo-api-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-api-authentication-api-openapi.yml
- filename: sivo-balances-api-openapi.yml
  format: yaml
  label: Sivo Balances API
  slug: sivo-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-balances-api-openapi.yml
- filename: sivo-beneficiaries-api-openapi.yml
  format: yaml
  label: Sivo Beneficiaries API
  slug: sivo-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-beneficiaries-api-openapi.yml
- filename: sivo-borrowers-api-openapi.yml
  format: yaml
  label: Sivo Borrowers API
  slug: sivo-borrowers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-borrowers-api-openapi.yml
- filename: sivo-capital-api-openapi.yml
  format: yaml
  label: Sivo Capital API
  slug: sivo-capital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-capital-api-openapi.yml
- filename: sivo-core-resources-api-openapi.yml
  format: yaml
  label: Sivo Core resources API
  slug: sivo-core-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-core-resources-api-openapi.yml
- filename: sivo-debt-line-management-api-openapi.yml
  format: yaml
  label: Sivo Debt Line Management API
  slug: sivo-debt-line-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-debt-line-management-api-openapi.yml
- filename: sivo-debt-lines-api-openapi.yml
  format: yaml
  label: Sivo Debt Lines API
  slug: sivo-debt-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-debt-lines-api-openapi.yml
- filename: sivo-loans-and-cards-api-openapi.yml
  format: yaml
  label: Sivo Loans and Cards API
  slug: sivo-loans-and-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-loans-and-cards-api-openapi.yml
- filename: sivo-oauth2-api-openapi.yml
  format: yaml
  label: Sivo Oauth2 API
  slug: sivo-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-oauth2-api-openapi.yml
- filename: sivo-payment-api-openapi.yml
  format: yaml
  label: Sivo Payment API
  slug: sivo-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payment-api-openapi.yml
- filename: sivo-payments-and-disbursements-api-openapi.yml
  format: yaml
  label: Sivo Payments and Disbursements API
  slug: sivo-payments-and-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payments-and-disbursements-api-openapi.yml
- filename: sivo-payments-api-openapi.yml
  format: yaml
  label: Sivo Payments API
  slug: sivo-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payments-api-openapi.yml
- filename: sivo-receivables-api-openapi.yml
  format: yaml
  label: Sivo Receivables API
  slug: sivo-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-receivables-api-openapi.yml
- filename: sivo-snbx-api-openapi.yml
  format: yaml
  label: Sivo Snbx API
  slug: sivo-snbx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-snbx-api-openapi.yml
- filename: sivo-transactions-api-openapi.yml
  format: yaml
  label: Sivo Transactions API
  slug: sivo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-transactions-api-openapi.yml
- filename: sivo-yield-management-api-openapi.yml
  format: yaml
  label: Sivo Yield Management API
  slug: sivo-yield-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-yield-management-api-openapi.yml
authorization_urls:
- https://dashboard.sivo.com/oauth/authorize
description: ''
docs: https://docs.sivo.com/docs/authentication
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Sivo Scopes
name_suffix: OAuth Scopes
note: 'The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one. The Authentication guide states API keys are unscoped: "Keys have no scopes and don''t expire"; checked 2026-12-24, no scopes reference page found.'
oauth_evidence: true
overview: 'Sivo uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://core.sivo.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sivo
provider_slug: sivo
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://core.sivo.com/oauth/token
  - authorizationUrl: https://dashboard.sivo.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://core.sivo.com/oauth/token
  name: OAuth2
  source: openapi/sivo-advance-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: sivo-scopes
source_filename: sivo-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/sivo-advance-api-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/sivo-advance-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://core.sivo.com/oauth/token\n  - flow: authorizationCode\n    authorizationUrl: https://dashboard.sivo.com/oauth/authorize\n    tokenUrl: https://core.sivo.com/oauth/token\nscopes: []\nnote: 'The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security\n  requirement references one. The Authentication guide states API keys are unscoped:\n  \"Keys have no scopes and don''t expire\"; checked 2026-12-24, no scopes reference\n  page found.'\ndocs: https://docs.sivo.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/sivo/scopes/sivo-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Fintech
- Embedded Finance
- Lending
- Debt Capital
- Payouts
- Debt as a Service
- Receivables
token_bound: false
token_urls:
- https://core.sivo.com/oauth/token
---
