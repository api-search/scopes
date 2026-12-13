---
api_specs:
- filename: rombik-app-cli-api-openapi.yml
  format: yaml
  label: rombik Cli API
  slug: rombik-app-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-cli-api-openapi.yml
- filename: rombik-app-me-api-openapi.yml
  format: yaml
  label: rombik Me API
  slug: rombik-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-me-api-openapi.yml
- filename: rombik-app-oauth-api-openapi.yml
  format: yaml
  label: rombik OAuth API
  slug: rombik-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-oauth-api-openapi.yml
- filename: rombik-app-openapi-json-api-openapi.yml
  format: yaml
  label: rombik Openapi.json API
  slug: rombik-app-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-openapi-json-api-openapi.yml
- filename: rombik-app-products-api-openapi.yml
  format: yaml
  label: rombik Products API
  slug: rombik-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-products-api-openapi.yml
- filename: rombik-app-r-api-openapi.yml
  format: yaml
  label: rombik R API
  slug: rombik-app-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-r-api-openapi.yml
- filename: rombik-app-render-api-openapi.yml
  format: yaml
  label: rombik Render API
  slug: rombik-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-render-api-openapi.yml
- filename: rombik-app-rombik-format-md-api-openapi.yml
  format: yaml
  label: rombik Rombik Format.md API
  slug: rombik-app-rombik-format-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-rombik-format-md-api-openapi.yml
- filename: rombik-app-skill-md-api-openapi.yml
  format: yaml
  label: rombik Skill.md API
  slug: rombik-app-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-skill-md-api-openapi.yml
- filename: rombik-app-top-up-api-openapi.yml
  format: yaml
  label: rombik Top Up API
  slug: rombik-app-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-top-up-api-openapi.yml
authorization_urls:
- https://rombik.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: rombik Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'rombik publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the rombik API on a user''s behalf.


  Tokens are issued from https://rombik.app/api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: rombik
provider_slug: rombik-app
schemes:
- description: '«Увійти через rombik»: користувач дає згоду у своєму акаунті, а застосунок отримує ключ до API від його імені. PKCE S256 обов’язковий для клієнтів без секрета.'
  flows:
  - authorizationUrl: https://rombik.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://rombik.app/api/v1/oauth/token
  name: OAuth2
  source: openapi/rombik-app-openapi.yml
scope_count: 4
scope_names:
- api
- email
- openid
- profile
scopes:
- description: виклики API від імені користувача (за його тарифом)
  flows:
  - authorizationCode
  scope: api
- description: пошта користувача
  flows:
  - authorizationCode
  scope: email
- description: видати id_token з ідентичністю
  flows:
  - authorizationCode
  scope: openid
- description: ім’я користувача
  flows:
  - authorizationCode
  scope: profile
slug: rombik-app-scopes
source_filename: rombik-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rombik-app-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/rombik-app-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://rombik.app/oauth/authorize\n    tokenUrl: https://rombik.app/api/v1/oauth/token\n  description: '«Увійти через rombik»: користувач дає згоду у своєму акаунті, а застосунок отримує\n    ключ до API від його імені. PKCE S256 обов’язковий для клієнтів без секрета.'\nscopes:\n- scope: api\n  description: виклики API від імені користувача (за його тарифом)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rombik-app-openapi.yml\n- scope: email\n  description: пошта користувача\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rombik-app-openapi.yml\n- scope: openid\n  description: видати id_token з ідентичністю\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rombik-app-openapi.yml\n- scope: profile\n  description: ім’я користувача\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/rombik-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rombik-app/scopes/rombik-app-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- CLI
- Telegram Bot
token_bound: false
token_urls:
- https://rombik.app/api/v1/oauth/token
---
