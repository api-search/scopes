---
api_specs:
- filename: thefork-customers-api-openapi.yml
  format: yaml
  label: TheFork Customers API
  slug: thefork-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-customers-api-openapi.yml
- filename: thefork-orders-api-openapi.yml
  format: yaml
  label: TheFork Orders API
  slug: thefork-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-orders-api-openapi.yml
- filename: thefork-reservations-api-openapi.yml
  format: yaml
  label: TheFork Reservations API
  slug: thefork-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-reservations-api-openapi.yml
- filename: thefork-reviews-api-openapi.yml
  format: yaml
  label: TheFork Reviews API
  slug: thefork-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-reviews-api-openapi.yml
- filename: thefork-booking-flow-api-openapi.yml
  format: yaml
  label: TheFork Booking flow API
  slug: thefork-booking-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-booking-flow-api-openapi.yml
- filename: thefork-create-api-openapi.yml
  format: yaml
  label: TheFork Create API
  slug: thefork-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-create-api-openapi.yml
- filename: thefork-data-api-openapi.yml
  format: yaml
  label: TheFork Data API
  slug: thefork-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-data-api-openapi.yml
- filename: thefork-logo-api-openapi.yml
  format: yaml
  label: TheFork Logo API
  slug: thefork-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-logo-api-openapi.yml
- filename: thefork-phone-api-openapi.yml
  format: yaml
  label: TheFork Phone API
  slug: thefork-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-phone-api-openapi.yml
- filename: thefork-review-flow-api-openapi.yml
  format: yaml
  label: TheFork Review flow API
  slug: thefork-review-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-review-flow-api-openapi.yml
- filename: thefork-1-api-openapi.yml
  format: yaml
  label: TheFork 1 API
  slug: thefork-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-1-api-openapi.yml
- filename: thefork-authentication-api-openapi.yml
  format: yaml
  label: TheFork Authentication API
  slug: thefork-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-authentication-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: TheFork Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'TheFork uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://auth.thefork.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TheFork
provider_slug: thefork
schemes:
- description: Auth0 OAuth 2.0 client credentials flow. Exchange client_id and client_secret for a bearer token at https://auth.thefork.io/oauth/token with audience https://api.thefork.io. Tokens expire after 8600 seconds.
  flows:
  - flow: clientCredentials
    tokenUrl: https://auth.thefork.io/oauth/token
  name: OAuth2ClientCredentials
  source: openapi/thefork-customers-api-openapi.yml
- description: Auth0 OAuth 2.0 client credentials flow. Exchange client_id and client_secret for a bearer token at https://auth.thefork.io/oauth/token with audience https://api.thefork.io. Tokens expire after 8600 seconds.
  flows:
  - flow: clientCredentials
    tokenUrl: https://auth.thefork.io/oauth/token
  name: OAuth2ClientCredentials
  source: openapi/thefork-reservations-api-openapi.yml
- description: Auth0 OAuth 2.0 client credentials flow. Exchange client_id and client_secret for a bearer token at https://auth.thefork.io/oauth/token with audience https://api.thefork.io. Tokens expire after 8600 seconds.
  flows:
  - flow: clientCredentials
    tokenUrl: https://auth.thefork.io/oauth/token
  name: OAuth2ClientCredentials
  source: openapi/thefork-reviews-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: thefork-scopes
source_filename: thefork-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-10-14'\nmethod: none\nsource: openapi/thefork-customers-api-openapi.yml, openapi/thefork-reservations-api-openapi.yml,\n  openapi/thefork-reviews-api-openapi.yml\nschemes:\n- name: OAuth2ClientCredentials\n  source: openapi/thefork-customers-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.thefork.io/oauth/token\n  description: Auth0 OAuth 2.0 client credentials flow. Exchange client_id and client_secret\n    for a bearer token at https://auth.thefork.io/oauth/token with audience https://api.thefork.io.\n    Tokens expire after 8600 seconds.\n- name: OAuth2ClientCredentials\n  source: openapi/thefork-reservations-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.thefork.io/oauth/token\n  description: Auth0 OAuth 2.0 client credentials flow. Exchange client_id and client_secret\n    for a bearer token at https://auth.thefork.io/oauth/token with audience https://api.thefork.io.\n    Tokens expire\
  \ after 8600 seconds.\n- name: OAuth2ClientCredentials\n  source: openapi/thefork-reviews-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.thefork.io/oauth/token\n  description: Auth0 OAuth 2.0 client credentials flow. Exchange client_id and client_secret\n    for a bearer token at https://auth.thefork.io/oauth/token with audience https://api.thefork.io.\n    Tokens expire after 8600 seconds.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/thefork/scopes/thefork-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Restaurant
- Reservations
- Booking
- Dining
- Point-of-Sale
- Marketplace
token_bound: false
token_urls:
- https://auth.thefork.io/oauth/token
---
