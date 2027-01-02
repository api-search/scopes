---
api_specs:
- filename: rappi-openapi-generated.yml
  format: yaml
  label: Rappi API
  slug: rappi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rappi/openapi/_ae-authored/rappi-openapi-generated.yml
authorization_urls:
- https://login.partners.rappi.com/authorize
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Rappi Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Rappi publishes 3 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Rappi API on a user''s behalf.


  Tokens are issued from https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/integrations/.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Rappi
provider_slug: rappi
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/integrations/
  name: Client_Credentials_Public_API
  source: openapi/rappi-openapi-generated.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/utils/
  name: Client_Credentials_Utils_services
  source: openapi/rappi-openapi-generated.yml
- flows:
  - authorizationUrl: https://login.partners.rappi.com/authorize
    flow: authorizationCode
    tokenUrl: https://login.partners.rappi.com/oauth/token
  name: Authorization_Code_PKCE_Merchant_token
  source: openapi/rappi-openapi-generated.yml
scope_count: 3
scope_names:
- email
- openid
- profile
scopes:
- description: ''
  flows:
  - authorizationCode
  scope: email
- description: ''
  flows:
  - authorizationCode
  scope: openid
- description: ''
  flows:
  - authorizationCode
  scope: profile
slug: rappi-scopes
source_filename: rappi-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: derived\nsource: openapi/rappi-openapi-generated.yml\nschemes:\n- name: Client_Credentials_Public_API\n  source: openapi/rappi-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/integrations/\n- name: Client_Credentials_Utils_services\n  source: openapi/rappi-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/utils/\n- name: Authorization_Code_PKCE_Merchant_token\n  source: openapi/rappi-openapi-generated.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://login.partners.rappi.com/authorize\n    tokenUrl: https://login.partners.rappi.com/oauth/token\nscopes:\n- scope: email\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rappi-openapi-generated.yml\n- scope: openid\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rappi-openapi-generated.yml\n- scope:\
  \ profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rappi-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/rappi/scopes/rappi-scopes.yml
summary_line: 3 scopes · clientCredentials/authorizationCode
tags:
- Delivery
- Food Delivery
- Grocery Delivery
- On-Demand
- Last Mile Delivery
- Logistics
- Super App
- Fintech
- Payments
- Marketplace
- Latin America
- Colombia
- Restaurant
token_bound: false
token_urls:
- https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/integrations/
- https://{NEW_DOMAIN}/restaurants/auth/v1/token/login/utils/
- https://login.partners.rappi.com/oauth/token
---
