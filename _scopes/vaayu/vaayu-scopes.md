---
api_specs:
- filename: vaayu-beta-api-openapi.yml
  format: yaml
  label: Vaayu Beta API
  slug: vaayu-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-beta-api-openapi.yml
- filename: vaayu-product-carbon-footprint-api-openapi.yml
  format: yaml
  label: Vaayu Product Carbon Footprint API
  slug: vaayu-product-carbon-footprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-product-carbon-footprint-api-openapi.yml
- filename: vaayu-shipment-api-openapi.yml
  format: yaml
  label: Vaayu Shipment API
  slug: vaayu-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-shipment-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Vaayu Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Vaayu uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://vaayu.eu.auth0.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vaayu
provider_slug: vaayu
schemes:
- description: To access the product carbon footprinting API, the token has to be requestested with an audience parameter (`aud`) to `https://api.vaayu.tech/pcf/v1/`, to get access.
  flows:
  - flow: clientCredentials
    tokenUrl: https://vaayu.eu.auth0.com/oauth/token
  name: Authorization
  source: openapi/vaayu-product-carbon-footprint-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://vaayu.eu.auth0.com/oauth/token
  name: OAuth2
  source: openapi/vaayu-shipment-v2-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: vaayu-scopes
source_filename: vaayu-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/vaayu-product-carbon-footprint-openapi.yml, openapi/vaayu-shipment-v2-openapi.yml\nschemes:\n- name: Authorization\n  source: openapi/vaayu-product-carbon-footprint-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://vaayu.eu.auth0.com/oauth/token\n  description: To access the product carbon footprinting API, the token has to be requestested\n    with an audience parameter (`aud`) to `https://api.vaayu.tech/pcf/v1/`, to get access.\n- name: OAuth2\n  source: openapi/vaayu-shipment-v2-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://vaayu.eu.auth0.com/oauth/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/vaayu/scopes/vaayu-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Carbon Accounting
- Sustainability
- Retail
- Fashion
- Life Cycle Assessment
- Emissions
- Climate
token_bound: false
token_urls:
- https://vaayu.eu.auth0.com/oauth/token
---
