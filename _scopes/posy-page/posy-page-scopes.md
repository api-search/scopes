---
authorization_urls:
- https://posy.page/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Posy Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Posy publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Posy API on a user''s behalf.


  Tokens are issued from https://posy.page/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Posy
provider_slug: posy-page
schemes:
- flows:
  - authorizationUrl: https://posy.page/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://posy.page/api/auth/oauth2/token
  name: oauth
  source: openapi/posy-page-openapi.json
scope_count: 1
scope_names:
- page:write
scopes:
- description: Read and edit your page
  flows:
  - authorizationCode
  scope: page:write
slug: posy-page-scopes
source_filename: posy-page-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/posy-page-openapi.json\nschemes:\n- name: oauth\n  source: openapi/posy-page-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://posy.page/api/auth/oauth2/authorize\n    tokenUrl: https://posy.page/api/auth/oauth2/token\nscopes:\n- scope: page:write\n  description: Read and edit your page\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/posy-page-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/posy-page/scopes/posy-page-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Link-in-bio
- Software-as-a-Service
- Personalization
- Artificial Intelligence
- Free Tier
token_bound: false
token_urls:
- https://posy.page/api/auth/oauth2/token
---
