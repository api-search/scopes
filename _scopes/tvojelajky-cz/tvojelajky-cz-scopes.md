---
authorization_urls:
- https://tvojelajky.cz/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: TvojeLajky.cz Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'TvojeLajky.cz publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the TvojeLajky.cz API on a user''s behalf.


  Tokens are issued from https://tvojelajky.cz/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TvojeLajky.cz
provider_slug: tvojelajky-cz
schemes:
- flows:
  - authorizationUrl: https://tvojelajky.cz/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://tvojelajky.cz/oauth/token
  name: OAuth
  source: openapi/tvojelajky-cz-openapi.yml
scope_count: 4
scope_names:
- orders:read
- orders:write
- wallet:read
- wallet:spend
scopes:
- description: Read own orders
  flows:
  - authorizationCode
  scope: orders:read
- description: Create own orders
  flows:
  - authorizationCode
  scope: orders:write
- description: Read wallet and budget
  flows:
  - authorizationCode
  scope: wallet:read
- description: Spend approved prepaid credit
  flows:
  - authorizationCode
  scope: wallet:spend
slug: tvojelajky-cz-scopes
source_filename: tvojelajky-cz-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tvojelajky-cz-openapi.yml\nschemes:\n- name: OAuth\n  source: openapi/tvojelajky-cz-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://tvojelajky.cz/oauth/authorize\n    tokenUrl: https://tvojelajky.cz/oauth/token\nscopes:\n- scope: orders:read\n  description: Read own orders\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tvojelajky-cz-openapi.yml\n- scope: orders:write\n  description: Create own orders\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tvojelajky-cz-openapi.yml\n- scope: wallet:read\n  description: Read wallet and budget\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tvojelajky-cz-openapi.yml\n- scope: wallet:spend\n  description: Spend approved prepaid credit\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tvojelajky-cz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tvojelajky-cz/scopes/tvojelajky-cz-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Instagram
- TikTok
- Followers
token_bound: false
token_urls:
- https://tvojelajky.cz/oauth/token
---
