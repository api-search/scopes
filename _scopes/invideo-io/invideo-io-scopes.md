---
authorization_urls: []
description: ''
docs: https://docs.invideo.io/account/sign-in
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: invideo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'invideo publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the invideo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: invideo
provider_slug: invideo-io
schemes: []
scope_count: 3
scope_names:
- mcp.full_access
- openid
- offline_access
scopes:
- description: Full access to the invideo MCP server for the signed-in person, in the workspaces chosen at sign-in (the only scope the protected resource advertises).
  flows: []
  scope: mcp.full_access
- description: OpenID Connect sign-in (advertised by the authorization server).
  flows: []
  scope: openid
- description: Refresh tokens (advertised by the authorization server; the device flow ends with an access token and a refresh token).
  flows: []
  scope: offline_access
slug: invideo-io-scopes
source_filename: invideo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.invideo.io/.well-known/oauth-authorization-server\n- https://mcp.invideo.io/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.invideo.io/account/sign-in\nscopes:\n- name: mcp.full_access\n  description: Full access to the invideo MCP server for the signed-in person, in the workspaces chosen at sign-in (the only scope the protected resource advertises).\n- name: openid\n  description: OpenID Connect sign-in (advertised by the authorization server).\n- name: offline_access\n  description: Refresh tokens (advertised by the authorization server; the device flow ends with an access token and a refresh token).\n"
source_yaml_url: https://artifacts.apis.io/invideo-io/scopes/invideo-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Video
- Video Editing
- Artificial Intelligence
- Generative AI
- MCP
- Agents
- CLI
token_bound: false
token_urls: []
---
