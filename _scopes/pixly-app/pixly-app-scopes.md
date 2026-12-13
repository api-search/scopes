---
api_specs:
- filename: pixly-app-account-api-openapi.yml
  format: yaml
  label: Pixly Account API
  slug: pixly-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-account-api-openapi.yml
- filename: pixly-app-jobs-api-openapi.yml
  format: yaml
  label: Pixly Jobs API
  slug: pixly-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-jobs-api-openapi.yml
- filename: pixly-app-tools-api-openapi.yml
  format: yaml
  label: Pixly Tools API
  slug: pixly-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-tools-api-openapi.yml
- filename: pixly-app-uploads-api-openapi.yml
  format: yaml
  label: Pixly Uploads API
  slug: pixly-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-uploads-api-openapi.yml
authorization_urls:
- https://pixly.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Pixly Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Pixly publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pixly API on a user''s behalf.


  Tokens are issued from https://pixly.app/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pixly
provider_slug: pixly-app
schemes:
- description: OAuth 2.1 with PKCE; public clients, dynamic registration or Client ID Metadata Documents.
  flows:
  - authorizationUrl: https://pixly.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://pixly.app/api/oauth/token
  name: oauth
  source: openapi/pixly-app-openapi.yml
scope_count: 1
scope_names:
- tools
scopes:
- description: Run Pixly tools with the account's credits; read its jobs and balance
  flows:
  - authorizationCode
  scope: tools
slug: pixly-app-scopes
source_filename: pixly-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pixly-app-openapi.yml\nschemes:\n- name: oauth\n  source: openapi/pixly-app-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://pixly.app/oauth/authorize\n    tokenUrl: https://pixly.app/api/oauth/token\n  description: OAuth 2.1 with PKCE; public clients, dynamic registration or Client ID Metadata\n    Documents.\nscopes:\n- scope: tools\n  description: Run Pixly tools with the account's credits; read its jobs and balance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pixly-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pixly-app/scopes/pixly-app-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Virtual Staging
- Real Estate
- AI Design
- Floor Plan Software
- Video Tours
- Property Lines
- Real Estate Marketing
token_bound: false
token_urls:
- https://pixly.app/api/oauth/token
---
