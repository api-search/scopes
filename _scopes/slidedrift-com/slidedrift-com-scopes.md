---
api_specs:
- filename: slidedrift-com-discovery-api-openapi.yml
  format: yaml
  label: SlideDrift Discovery API
  slug: slidedrift-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-discovery-api-openapi.yml
- filename: slidedrift-com-mcp-api-openapi.yml
  format: yaml
  label: SlideDrift MCP API
  slug: slidedrift-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-mcp-api-openapi.yml
- filename: slidedrift-com-openapi-json-api-openapi.yml
  format: yaml
  label: SlideDrift Openapi.json API
  slug: slidedrift-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-openapi-json-api-openapi.yml
- filename: slidedrift-com-slidedrift-agent-api-api-openapi.yml
  format: yaml
  label: SlideDrift SlideDrift Agent API
  slug: slidedrift-com-slidedrift-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-slidedrift-agent-api-api-openapi.yml
authorization_urls:
- https://slidedrift.com/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: SlideDrift Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'SlideDrift uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://slidedrift.com/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SlideDrift
provider_slug: slidedrift-com
schemes:
- description: OAuth 2.1 authorization-code flow with PKCE. Supabase handles identity authorization. SlideDrift's access-token hook adds signed application permissions, and the MCP server validates issuer, audience, expiry, enabled connection state, ownership, and those permissions on every request.
  flows:
  - authorizationUrl: https://slidedrift.com/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://slidedrift.com/api/auth/oauth2/token
  name: slideDriftOAuth
  source: openapi/slidedrift-com-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: slidedrift-com-scopes
source_filename: slidedrift-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: none\nsource: openapi/slidedrift-com-openapi.json\nschemes:\n- name: slideDriftOAuth\n  source: openapi/slidedrift-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://slidedrift.com/api/auth/oauth2/authorize\n    tokenUrl: https://slidedrift.com/api/auth/oauth2/token\n  description: OAuth 2.1 authorization-code flow with PKCE. Supabase handles identity authorization.\n    SlideDrift's access-token hook adds signed application permissions, and the MCP server validates\n    issuer, audience, expiry, enabled connection state, ownership, and those permissions on\n    every request.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/slidedrift-com/scopes/slidedrift-com-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Software-as-a-Service
- LinkedIn
- Content Creation
- Automation
token_bound: false
token_urls:
- https://slidedrift.com/api/auth/oauth2/token
---
