---
api_specs:
- filename: paradev-formerly-superset-discovery-api-openapi.yml
  format: yaml
  label: Paradev Discovery API
  slug: paradev-formerly-superset-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradev-formerly-superset/openapi/paradev-formerly-superset-discovery-api-openapi.yml
- filename: paradev-formerly-superset-mcp-api-openapi.yml
  format: yaml
  label: Paradev MCP API
  slug: paradev-formerly-superset-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradev-formerly-superset/openapi/paradev-formerly-superset-mcp-api-openapi.yml
- filename: paradev-formerly-superset-oauth-api-openapi.yml
  format: yaml
  label: Paradev OAuth API
  slug: paradev-formerly-superset-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradev-formerly-superset/openapi/paradev-formerly-superset-oauth-api-openapi.yml
authorization_urls:
- https://api.superset.sh/api/auth/oauth2/authorize
description: ''
docs: https://paradev.com/auth.md
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Paradev Scopes
name_suffix: OAuth Scopes
note: Same four scopes are advertised in scopes_supported at https://api.paradev.com/.well-known/oauth-protected-resource and https://api.paradev.com/.well-known/oauth-authorization-server (both HTTP 200, 2026-12-23). Tokens are scoped to the active organization; there are no resource-level scopes.
oauth_evidence: true
overview: 'Paradev publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Paradev API on a user''s behalf.


  Tokens are issued from https://api.superset.sh/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Paradev
provider_slug: paradev-formerly-superset
schemes:
- description: OAuth 2.1 authorization code + PKCE with RFC 7591 dynamic client registration.
  flows:
  - authorizationUrl: https://api.superset.sh/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.superset.sh/api/auth/oauth2/token
  name: oauth2
  source: openapi/paradev-formerly-superset-openapi.yml
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: User email
  flows:
  - authorizationCode
  scope: email
- description: Refresh tokens
  flows:
  - authorizationCode
  scope: offline_access
- description: OpenID Connect identity
  flows:
  - authorizationCode
  scope: openid
- description: User profile
  flows:
  - authorizationCode
  scope: profile
slug: paradev-formerly-superset-scopes
source_filename: paradev-formerly-superset-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://paradev.com/auth.md\nschemes:\n- name: oauth2\n  source: openapi/paradev-formerly-superset-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.superset.sh/api/auth/oauth2/authorize\n    tokenUrl: https://api.superset.sh/api/auth/oauth2/token\n  description: OAuth 2.1 authorization code + PKCE with RFC 7591 dynamic client registration.\nscopes:\n- scope: email\n  description: User email\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/paradev-formerly-superset-openapi.yml\n- scope: offline_access\n  description: Refresh tokens\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/paradev-formerly-superset-openapi.yml\n- scope: openid\n  description: OpenID Connect identity\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/paradev-formerly-superset-openapi.yml\n- scope: profile\n  description: User profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/paradev-formerly-superset-openapi.yml\n\
  docs: https://paradev.com/auth.md\nnote: Same four scopes are advertised in scopes_supported at https://api.paradev.com/.well-known/oauth-protected-resource and https://api.paradev.com/.well-known/oauth-authorization-server (both HTTP 200,\n  2026-12-23). Tokens are scoped to the active organization; there are no resource-level scopes.\n"
source_yaml_url: https://artifacts.apis.io/paradev-formerly-superset/scopes/paradev-formerly-superset-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- AI Coding Agents
- Developer Tools
- MCP
- Version Control
- Automation
- Open Source
- Agent Orchestration
token_bound: false
token_urls:
- https://api.superset.sh/api/auth/oauth2/token
---
