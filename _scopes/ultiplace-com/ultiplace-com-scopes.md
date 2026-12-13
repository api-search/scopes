---
authorization_urls:
- https://www.ultiplace.com/api/mcp/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Ultiplace Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Ultiplace uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://www.ultiplace.com/api/mcp/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ultiplace
provider_slug: ultiplace-com
schemes:
- description: OAuth 2.0 Authorization Code Flow (PKCE supporte). Backend supporte aussi en interne X-Ultiplace-Key et Bearer Firebase ID Token pour les integrations directes (voir https://www.ultiplace.com/ai/api-reference).
  flows:
  - authorizationUrl: https://www.ultiplace.com/api/mcp/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://www.ultiplace.com/api/mcp/oauth/token
  name: oauth2
  source: openapi/ultiplace-com-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: ultiplace-com-scopes
source_filename: ultiplace-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: none\nsource: openapi/ultiplace-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/ultiplace-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.ultiplace.com/api/mcp/oauth/authorize\n    tokenUrl: https://www.ultiplace.com/api/mcp/oauth/token\n  description: OAuth 2.0 Authorization Code Flow (PKCE supporte). Backend supporte aussi en\n    interne X-Ultiplace-Key et Bearer Firebase ID Token pour les integrations directes (voir\n    https://www.ultiplace.com/ai/api-reference).\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/ultiplace-com/scopes/ultiplace-com-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Trade Shows
- Artificial Intelligence
- Virtual Events
- Directory
- France
token_bound: false
token_urls:
- https://www.ultiplace.com/api/mcp/oauth/token
---
