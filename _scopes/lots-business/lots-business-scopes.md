---
api_specs:
- filename: lots-business-openapi.yml
  format: yaml
  label: LotsBusiness API
  slug: lots-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lots-business/openapi/lots-business-openapi.yml
authorization_urls:
- https://api.lots.business/api/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: LotsBusiness Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LotsBusiness publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the LotsBusiness API on a user''s behalf.


  Tokens are issued from https://api.lots.business/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LotsBusiness
provider_slug: lots-business
schemes:
- description: 'OAuth 2.1 with PKCE. Clients register dynamically: see /.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://api.lots.business/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.lots.business/api/oauth/token
  name: oauth2
  source: openapi/lots-business-openapi.yml
scope_count: 6
scope_names:
- mcp:delete
- mcp:money
- mcp:read
- mcp:send
- mcp:write
- offline_access
scopes:
- description: Delete
  flows:
  - authorizationCode
  scope: mcp:delete
- description: Actions that involve money
  flows:
  - authorizationCode
  scope: mcp:money
- description: Read your data
  flows:
  - authorizationCode
  scope: mcp:read
- description: Send and publish
  flows:
  - authorizationCode
  scope: mcp:send
- description: Create and change your data
  flows:
  - authorizationCode
  scope: mcp:write
- description: Stay signed in (refresh tokens)
  flows:
  - authorizationCode
  scope: offline_access
slug: lots-business-scopes
source_filename: lots-business-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/lots-business-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/lots-business-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.lots.business/api/oauth/authorize\n    tokenUrl: https://api.lots.business/api/oauth/token\n  description: 'OAuth 2.1 with PKCE. Clients register dynamically: see /.well-known/oauth-authorization-server.'\nscopes:\n- scope: mcp:delete\n  description: Delete\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/lots-business-openapi.yml\n- scope: mcp:money\n  description: Actions that involve money\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/lots-business-openapi.yml\n- scope: mcp:read\n  description: Read your data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/lots-business-openapi.yml\n- scope: mcp:send\n  description: Send and publish\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/lots-business-openapi.yml\n\
  - scope: mcp:write\n  description: Create and change your data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/lots-business-openapi.yml\n- scope: offline_access\n  description: Stay signed in (refresh tokens)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/lots-business-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/lots-business/scopes/lots-business-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Business
- Websites
- Artificial Intelligence
- Email
- Branding
token_bound: false
token_urls:
- https://api.lots.business/api/oauth/token
---
