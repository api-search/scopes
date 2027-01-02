---
authorization_urls:
- https://always-on.cloud/oauth/authorize
description: ''
docs: https://always-on.cloud/docs/concepts/authentication.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AlwaysOn Memory Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AlwaysOn Memory publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AlwaysOn Memory API on a user''s behalf.


  Tokens are issued from https://always-on.cloud/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AlwaysOn Memory
provider_slug: always-on-cloud
schemes: []
scope_count: 5
scope_names:
- mcp:access
- offline_access
- openid
- profile
- email
scopes:
- description: Access to the Memory MCP resource https://always-on.cloud/mcp (required by the server card).
  flows: []
  scope: mcp:access
- description: Refresh tokens (rotating refresh tokens per the authentication docs).
  flows: []
  scope: offline_access
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: OpenID Connect profile claims.
  flows: []
  scope: profile
- description: OpenID Connect email claim.
  flows: []
  scope: email
slug: always-on-cloud-scopes
source_filename: always-on-cloud-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: AlwaysOn Memory OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://always-on.cloud/.well-known/oauth-authorization-server\n- https://always-on.cloud/.well-known/oauth-protected-resource\ndocs: https://always-on.cloud/docs/concepts/authentication.md\nauthorization_server: https://always-on.cloud\nauthorization_endpoint: https://always-on.cloud/oauth/authorize\ntoken_endpoint: https://always-on.cloud/oauth/token\nregistration_endpoint: https://always-on.cloud/oauth/register\nscopes:\n- name: mcp:access\n  description: Access to the Memory MCP resource https://always-on.cloud/mcp (required by the server card).\n- name: offline_access\n  description: Refresh tokens (rotating refresh tokens per the authentication docs).\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: OpenID Connect profile claims.\n- name: email\n  description: OpenID Connect email claim.\n"
source_yaml_url: https://artifacts.apis.io/always-on-cloud/scopes/always-on-cloud-scopes.yml
summary_line: 5 scopes
tags:
- AI Agents
- Memory
- MCP
- Developer Tools
- Knowledge Management
- OAuth
- Collaboration
token_bound: false
token_urls:
- https://always-on.cloud/oauth/token
---
