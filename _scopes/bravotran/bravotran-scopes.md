---
api_specs:
- filename: bravotran-authentication-api-openapi.yml
  format: yaml
  label: BravoTran Authentication API
  slug: bravotran-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-authentication-api-openapi.yml
- filename: bravotran-events-api-openapi.yml
  format: yaml
  label: BravoTran Events API
  slug: bravotran-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-events-api-openapi.yml
- filename: bravotran-jobs-api-openapi.yml
  format: yaml
  label: BravoTran Jobs API
  slug: bravotran-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-jobs-api-openapi.yml
- filename: bravotran-orgs-api-openapi.yml
  format: yaml
  label: BravoTran Orgs API
  slug: bravotran-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-orgs-api-openapi.yml
- filename: bravotran-outbound-payables-invoices-api-openapi.yml
  format: yaml
  label: BravoTran Outbound Payables Invoices API
  slug: bravotran-outbound-payables-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-outbound-payables-invoices-api-openapi.yml
- filename: bravotran-payables-invoices-api-openapi.yml
  format: yaml
  label: BravoTran Payables Invoices API
  slug: bravotran-payables-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-payables-invoices-api-openapi.yml
- filename: bravotran-supporting-data-api-openapi.yml
  format: yaml
  label: BravoTran Supporting Data API
  slug: bravotran-supporting-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-supporting-data-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: BravoTran Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'BravoTran uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://api.yourserver.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BravoTran
provider_slug: bravotran
schemes:
- description: 'BravoTran → Partner: OAuth 2.0 client credentials flow.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.yourserver.com/oauth/token
  name: OAuth2.0-Partner
  source: openapi/bravotran-openapi.yml
- description: 'Partner → BravoTran: OAuth 2.0 client credentials flow. Authenticate to the token endpoint with a client ID and client secret or with a certificate (signed JWT), then send the access token as `Authorization: Bearer <access_token>`. See [Authentication](#section/Authentication).'
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.bravotran.com/oauth/token
  name: OAuth2.0-BravoTran
  source: openapi/bravotran-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: bravotran-scopes
source_filename: bravotran-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: none\nsource: openapi/bravotran-openapi.yml\nschemes:\n- name: OAuth2.0-Partner\n  source: openapi/bravotran-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.yourserver.com/oauth/token\n  description: 'BravoTran → Partner: OAuth 2.0 client credentials flow.'\n- name: OAuth2.0-BravoTran\n  source: openapi/bravotran-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.bravotran.com/oauth/token\n  description: 'Partner → BravoTran: OAuth 2.0 client credentials flow. Authenticate to the\n    token endpoint with a client ID and client secret or with a certificate (signed JWT), then\n    send the access token as `Authorization: Bearer <access_token>`. See [Authentication](#section/Authentication).'\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/bravotran/scopes/bravotran-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Freight Forwarding
- Logistics
- Accounts Payable
- Accounts Receivable
- Cash Application
- Invoice Automation
- Finance Automation
token_bound: false
token_urls:
- https://api.yourserver.com/oauth/token
- https://api.bravotran.com/oauth/token
---
