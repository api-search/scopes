---
api_specs:
- filename: pedidos-ya-authentication-api-openapi.yml
  format: yaml
  label: PedidosYa Authentication API
  slug: pedidos-ya-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-authentication-api-openapi.yml
- filename: pedidos-ya-catalog-api-openapi.yml
  format: yaml
  label: PedidosYa Catalog API
  slug: pedidos-ya-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-catalog-api-openapi.yml
- filename: pedidos-ya-category-api-openapi.yml
  format: yaml
  label: PedidosYa Category API
  slug: pedidos-ya-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-category-api-openapi.yml
- filename: pedidos-ya-order-api-openapi.yml
  format: yaml
  label: PedidosYa Order API
  slug: pedidos-ya-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-order-api-openapi.yml
- filename: pedidos-ya-outlet-management-api-openapi.yml
  format: yaml
  label: PedidosYa Outlet Management API
  slug: pedidos-ya-outlet-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-outlet-management-api-openapi.yml
- filename: pedidos-ya-promotion-api-openapi.yml
  format: yaml
  label: PedidosYa Promotion API
  slug: pedidos-ya-promotion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-promotion-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: PedidosYa Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'PedidosYa uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from /v2/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PedidosYa
provider_slug: pedidos-ya
schemes:
- description: DH Partner API uses OAuth2 with the Client Credentials flow
  flows:
  - flow: clientCredentials
    tokenUrl: /v2/oauth/token
  name: oAuth2ClientCredentials
  source: openapi/pedidos-ya-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: pedidos-ya-scopes
source_filename: pedidos-ya-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: none\nsource: openapi/pedidos-ya-openapi.yml\nschemes:\n- name: oAuth2ClientCredentials\n  source: openapi/pedidos-ya-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /v2/oauth/token\n  description: DH Partner API uses OAuth2 with the Client Credentials flow\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/pedidos-ya/scopes/pedidos-ya-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Food Delivery
- Quick Commerce
- Marketplace
- Order
- Catalog
- Promotions
- Latin America
token_bound: false
token_urls:
- /v2/oauth/token
---
