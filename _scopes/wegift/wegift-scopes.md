---
api_specs:
- filename: wegift-balance-api-openapi.yml
  format: yaml
  label: Wegift Balance API
  slug: wegift-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-balance-api-openapi.yml
- filename: wegift-orders-api-openapi.yml
  format: yaml
  label: Wegift Orders API
  slug: wegift-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-orders-api-openapi.yml
- filename: wegift-products-api-openapi.yml
  format: yaml
  label: Wegift Products API
  slug: wegift-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-products-api-openapi.yml
- filename: wegift-shop-api-openapi.yml
  format: yaml
  label: Wegift Shop API
  slug: wegift-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-shop-api-openapi.yml
- filename: wegift-utility-api-openapi.yml
  format: yaml
  label: Wegift Utility API
  slug: wegift-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-utility-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developer.runa.io/best-practices/authentication#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Wegift Scopes
name_suffix: OAuth Scopes
note: These are API-key scopes, not OAuth scopes (the API declares only an X-Api-Key apiKey scheme). Each production key carries scopes chosen at creation; a call outside its scopes is rejected with 403 forbidden. Keys created before scopes were introduced have every scope. The spec does not declare these scopes.
oauth_evidence: true
overview: 'Wegift publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wegift API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wegift
provider_slug: wegift
schemes: []
scope_count: 6
scope_names:
- read:ping
- read:balance
- read:order
- create:order
- read:product
- write:shop
scopes:
- description: ''
  flows: []
  scope: read:ping
- description: ''
  flows: []
  scope: read:balance
- description: ''
  flows: []
  scope: read:order
- description: ''
  flows: []
  scope: create:order
- description: ''
  flows: []
  scope: read:product
- description: ''
  flows: []
  scope: write:shop
slug: wegift-scopes
source_filename: wegift-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer.runa.io/best-practices/authentication\ndocs: https://developer.runa.io/best-practices/authentication#scopes\nnote: These are API-key scopes, not OAuth scopes (the API declares only an X-Api-Key apiKey scheme). Each production key carries scopes chosen at creation; a call outside its scopes is rejected with 403 forbidden. Keys created before scopes were introduced have every scope. The spec does not declare these scopes.\nscopes:\n- name: read:ping\n  operations: [ping]\n- name: read:balance\n  operations: [getBalance]\n- name: read:order\n  operations: [listOrders, getOrder, estimateOrder]\n- name: create:order\n  operations: [createOrder]\n- name: read:product\n  operations: [listProducts, getProduct, listProductCountries, listProductCategories]\n- name: write:shop\n  operations: [createShopHandoff, getShopHandoff]\n"
source_yaml_url: https://artifacts.apis.io/wegift/scopes/wegift-scopes.yml
summary_line: 6 scopes
tags:
- Company
token_bound: false
token_urls: []
---
