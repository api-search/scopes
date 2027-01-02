---
authorization_urls: []
description: OAuth 2.1 scopes advertised by the AIBanana2.com authorization server for its single protected resource, the MCP server at https://aibanana2.com/mcp. The scopes match the OpenID Connect baseline plus offline_access for refresh tokens; the tools a client can call (stage_room, list_uploads, list_models, get_task, list_tasks, get_credits) are not scope-gated on top of these.
docs: https://aibanana2.com/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AIBanana2.com Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AIBanana2.com publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AIBanana2.com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AIBanana2.com
provider_slug: aibanana2-com
schemes:
- authorization_endpoint: https://aibanana2.com/api/auth/mcp/authorize
  docs: https://aibanana2.com/mcp-server
  grant_types:
  - authorization_code
  - refresh_token
  name: AIBanana2.com MCP OAuth
  protected_resource: https://aibanana2.com/.well-known/oauth-protected-resource
  token_endpoint: https://aibanana2.com/api/auth/mcp/token
  type: oauth2
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: Issue an ID token identifying the signed-in AIBanana2.com user.
  flows: []
  scope: openid
- description: Basic profile information about the authenticated user.
  flows: []
  scope: profile
- description: The user's email address.
  flows: []
  scope: email
- description: Issue a refresh token so the client can renew access without reprompting the user.
  flows: []
  scope: offline_access
slug: aibanana2-com-scopes
source_filename: aibanana2-com-scopes.yml
source_heading: OAuth Scopes
source_url: https://aibanana2.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aibanana2.com/.well-known/oauth-authorization-server\nsources:\n- https://aibanana2.com/.well-known/oauth-authorization-server\n- https://aibanana2.com/.well-known/oauth-protected-resource\n- https://aibanana2.com/mcp-server\ndocs: https://aibanana2.com/mcp-server\ndescription: >-\n  OAuth 2.1 scopes advertised by the AIBanana2.com authorization server for\n  its single protected resource, the MCP server at https://aibanana2.com/mcp.\n  The scopes match the OpenID Connect baseline plus offline_access for\n  refresh tokens; the tools a client can call (stage_room, list_uploads,\n  list_models, get_task, list_tasks, get_credits) are not scope-gated on top\n  of these.\nschemes:\n- name: AIBanana2.com MCP OAuth\n  type: oauth2\n  grant_types: [authorization_code, refresh_token]\n  authorization_endpoint: https://aibanana2.com/api/auth/mcp/authorize\n  token_endpoint: https://aibanana2.com/api/auth/mcp/token\n  protected_resource:\
  \ https://aibanana2.com/.well-known/oauth-protected-resource\n  docs: https://aibanana2.com/mcp-server\nscopes:\n- scope: openid\n  description: Issue an ID token identifying the signed-in AIBanana2.com user.\n  schemes: [AIBanana2.com MCP OAuth]\n- scope: profile\n  description: Basic profile information about the authenticated user.\n  schemes: [AIBanana2.com MCP OAuth]\n- scope: email\n  description: The user's email address.\n  schemes: [AIBanana2.com MCP OAuth]\n- scope: offline_access\n  description: Issue a refresh token so the client can renew access without\n    reprompting the user.\n  schemes: [AIBanana2.com MCP OAuth]\n"
source_yaml_url: https://artifacts.apis.io/aibanana2-com/scopes/aibanana2-com-scopes.yml
summary_line: 4 scopes
tags:
- Virtual Staging
- Real Estate
- Interior Design
- Listing Photos
- AI Image Generation
- Photo Editing
- MCP
token_bound: false
token_urls: []
---
