---
api_specs:
- filename: bolt-financial-software-account-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Account API
  slug: bolt-financial-software-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-account-api-openapi.yml
- filename: bolt-financial-software-configuration-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Configuration API
  slug: bolt-financial-software-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-configuration-api-openapi.yml
- filename: bolt-financial-software-oauth-api-openapi.yml
  format: yaml
  label: Bolt Financial Software OAuth API
  slug: bolt-financial-software-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-oauth-api-openapi.yml
- filename: bolt-financial-software-orders-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Orders API
  slug: bolt-financial-software-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-orders-api-openapi.yml
- filename: bolt-financial-software-statements-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Statements API
  slug: bolt-financial-software-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-statements-api-openapi.yml
- filename: bolt-financial-software-testing-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Testing API
  slug: bolt-financial-software-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-testing-api-openapi.yml
- filename: bolt-financial-software-transactions-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Transactions API
  slug: bolt-financial-software-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-transactions-api-openapi.yml
- filename: bolt-financial-software-webhooks-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Webhooks API
  slug: bolt-financial-software-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-webhooks-api-openapi.yml
authorization_urls:
- https://api.bolt.com/v1/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Bolt Financial Software Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Bolt Financial Software publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bolt Financial Software API on a user''s behalf.


  Tokens are issued from https://api.bolt.com/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bolt Financial Software
provider_slug: bolt-financial-software
schemes:
- description: 'Bolt utilizes the OAuth flow that developers can use to attain access to Bolt Account data via APIs.

    For all APIs that require authorization, please provide your `access_token` returned from `/v1/oauth/token` via the basic auth bearer header `Authorization: bearer ${TOKEN}`.

    [Read more about the OAuth token endpoint.](/api-bolt/#tag/OAuth)'
  flows:
  - authorizationUrl: https://api.bolt.com/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.bolt.com/v1/oauth/token
  name: OAuth
  source: openapi/bolt-financial-software-openapi.yaml
scope_count: 3
scope_names:
- bolt.account.manage
- bolt.account.view
- openid
scopes:
- description: This scope grants permissions to perform read/edit/delete actions on Bolt Account data
  flows:
  - authorizationCode
  scope: bolt.account.manage
- description: This scope grants permissions to perform read only actions on Bolt Account data
  flows:
  - authorizationCode
  scope: bolt.account.view
- description: This scope grants permissions that enable Bolt SSO by granting an id token JWT that stores account data. Not used in v1/account endpoints
  flows:
  - authorizationCode
  scope: openid
slug: bolt-financial-software-scopes
source_filename: bolt-financial-software-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: derived\nsource: openapi/bolt-financial-software-openapi.yaml\nschemes:\n- name: OAuth\n  source: openapi/bolt-financial-software-openapi.yaml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.bolt.com/v1/oauth/authorize\n    tokenUrl: https://api.bolt.com/v1/oauth/token\n  description: |-\n    Bolt utilizes the OAuth flow that developers can use to attain access to Bolt Account data via APIs.\n    For all APIs that require authorization, please provide your `access_token` returned from `/v1/oauth/token` via the basic auth bearer header `Authorization: bearer ${TOKEN}`.\n    [Read more about the OAuth token endpoint.](/api-bolt/#tag/OAuth)\nscopes:\n- scope: bolt.account.manage\n  description: This scope grants permissions to perform read/edit/delete actions on Bolt Account\n    data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bolt-financial-software-openapi.yaml\n- scope: bolt.account.view\n  description:\
  \ This scope grants permissions to perform read only actions on Bolt Account data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bolt-financial-software-openapi.yaml\n- scope: openid\n  description: This scope grants permissions that enable Bolt SSO by granting an id token JWT\n    that stores account data. Not used in v1/account endpoints\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bolt-financial-software-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/bolt-financial-software/scopes/bolt-financial-software-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Payments
- Checkout
- Fraud Prevention
token_bound: false
token_urls:
- https://api.bolt.com/v1/oauth/token
---
