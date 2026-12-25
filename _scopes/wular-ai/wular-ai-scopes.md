---
api_specs:
- filename: wular-ai-events-api-openapi.yml
  format: yaml
  label: Wular Events API
  slug: wular-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-events-api-openapi.yml
- filename: wular-ai-me-api-openapi.yml
  format: yaml
  label: Wular Me API
  slug: wular-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-me-api-openapi.yml
- filename: wular-ai-organizations-api-openapi.yml
  format: yaml
  label: Wular Organizations API
  slug: wular-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wular-ai/openapi/wular-ai-organizations-api-openapi.yml
authorization_urls:
- https://auth.wular.ai/api/auth/oauth2/authorize
description: ''
docs: https://auth.wular.ai/docs/scopes
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Wular Scopes
name_suffix: OAuth Scopes
note: The Admin API uses a key, not a scope.
oauth_evidence: true
overview: 'Wular publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wular API on a user''s behalf.


  Tokens are issued from https://auth.wular.ai/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wular
provider_slug: wular-ai
schemes:
- flows:
  - authorizationUrl: https://auth.wular.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://auth.wular.ai/api/auth/oauth2/token
  name: OAuth2
  source: openapi/wular-ai-auth-openapi.yml
scope_count: 6
scope_names:
- openid
- profile
- email
- offline_access
- organizations:read
- organizations:write
scopes:
- description: Sign-in and an ID token with `sub`.
  flows: []
  scope: openid
- description: '`name` and `picture`.'
  flows: []
  scope: profile
- description: '`email` and `email_verified`.'
  flows: []
  scope: email
- description: A refresh token.
  flows: []
  scope: offline_access
- description: The user's workspaces and roles (Workspaces API, MCP read tools). Spec text "Read your workspaces and member roles".
  flows:
  - authorizationCode
  scope: organizations:read
- description: Manages a workspace's members, apps and agents as the user. Granted only to an MCP client for resource <issuer>/mcp; the user confirms it on the consent page every time.
  flows: []
  scope: organizations:write
slug: wular-ai-scopes
source_filename: wular-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://auth.wular.ai/docs/scopes\ndocs: https://auth.wular.ai/docs/scopes\nschemes:\n- name: OAuth2\n  source: openapi/wular-ai-auth-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.wular.ai/api/auth/oauth2/authorize\n    tokenUrl: https://auth.wular.ai/api/auth/oauth2/token\nscopes:\n- scope: openid\n  description: Sign-in and an ID token with `sub`.\n  sources: [https://auth.wular.ai/docs/scopes]\n- scope: profile\n  description: '`name` and `picture`.'\n  sources: [https://auth.wular.ai/docs/scopes]\n- scope: email\n  description: '`email` and `email_verified`.'\n  sources: [https://auth.wular.ai/docs/scopes]\n- scope: offline_access\n  description: A refresh token.\n  sources: [https://auth.wular.ai/docs/scopes]\n- scope: organizations:read\n  description: The user's workspaces and roles (Workspaces API, MCP read tools). Spec text \"Read your workspaces and member roles\".\n  flows:\
  \ [authorizationCode]\n  operations: [listMyOrganizations]\n  sources: [openapi/wular-ai-auth-openapi.yml, https://auth.wular.ai/docs/scopes]\n- scope: organizations:write\n  description: Manages a workspace's members, apps and agents as the user. Granted only to an MCP client for resource <issuer>/mcp; the user confirms it on the consent page every time.\n  sources: [https://auth.wular.ai/docs/scopes, https://auth.wular.ai/docs/mcp]\nnote: The Admin API uses a key, not a scope.\n"
source_yaml_url: https://artifacts.apis.io/wular-ai/scopes/wular-ai-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Company
- Authentication
- OpenID Connect
- Identity
- AI Agents
- MCP
- Data Platform
- Self-Hosted
token_bound: false
token_urls:
- https://auth.wular.ai/api/auth/oauth2/token
---
