---
api_specs:
- filename: adagasolutions-lu-mcp-api-openapi.yml
  format: yaml
  label: Adaga solutions MCP API
  slug: adagasolutions-lu-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adagasolutions-lu/openapi/adagasolutions-lu-mcp-api-openapi.yml
authorization_urls:
- https://console.apify.com/authorize/oauth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Adaga solutions Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Adaga solutions publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Adaga solutions API on a user''s behalf.


  Tokens are issued from https://console-backend.apify.com/oauth/apps/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Adaga solutions
provider_slug: adagasolutions-lu
schemes:
- description: Apify authorization server. The facade accepts the resulting access token as a Bearer credential.
  flows:
  - authorizationUrl: https://console.apify.com/authorize/oauth
    flow: authorizationCode
    tokenUrl: https://console-backend.apify.com/oauth/apps/token
  name: apifyOAuth
  source: openapi/adagasolutions-lu-openapi.json
scope_count: 4
scope_names:
- email
- full_api_access
- openid
- profile
scopes:
- description: Email claim
  flows:
  - authorizationCode
  scope: email
- description: Call Apify Actors with the user's account and quota
  flows:
  - authorizationCode
  scope: full_api_access
- description: OpenID Connect identity
  flows:
  - authorizationCode
  scope: openid
- description: Basic profile
  flows:
  - authorizationCode
  scope: profile
slug: adagasolutions-lu-scopes
source_filename: adagasolutions-lu-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/adagasolutions-lu-openapi.json\nschemes:\n- name: apifyOAuth\n  source: openapi/adagasolutions-lu-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://console.apify.com/authorize/oauth\n    tokenUrl: https://console-backend.apify.com/oauth/apps/token\n  description: Apify authorization server. The facade accepts the resulting access token as\n    a Bearer credential.\nscopes:\n- scope: email\n  description: Email claim\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/adagasolutions-lu-openapi.json\n- scope: full_api_access\n  description: Call Apify Actors with the user's account and quota\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/adagasolutions-lu-openapi.json\n- scope: openid\n  description: OpenID Connect identity\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/adagasolutions-lu-openapi.json\n- scope: profile\n  description: Basic profile\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/adagasolutions-lu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/adagasolutions-lu/scopes/adagasolutions-lu-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- Full-stack Development
- Artificial Intelligence
- Software-as-a-Service
- Luxembourg
token_bound: false
token_urls:
- https://console-backend.apify.com/oauth/apps/token
---
