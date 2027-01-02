---
authorization_urls: []
description: ''
docs: https://novadata.io/docs/mcp/overview-and-security
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Nova Scopes
name_suffix: OAuth Scopes
note: 'scopes_supported as published by the authorization server. Data access is not scoped by OAuth scope: the docs state access follows the signed-in person''s role (Admin sees every workspace, a member the workspaces where they have a seat) and is re-read on every request.'
oauth_evidence: true
overview: 'Nova publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nova API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nova
provider_slug: novadata-io
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email claim
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: novadata-io-scopes
source_filename: novadata-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://auth.novadata.io/.well-known/oauth-authorization-server\ndocs: https://novadata.io/docs/mcp/overview-and-security\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email claim\n- name: offline_access\n  description: Refresh tokens\nnote: 'scopes_supported as published by the authorization server. Data access is not scoped by OAuth scope: the\n  docs state access follows the signed-in person''s role (Admin sees every workspace, a member the workspaces where\n  they have a seat) and is re-read on every request.'\n"
source_yaml_url: https://artifacts.apis.io/novadata-io/scopes/novadata-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Amazon
- E-Commerce
- Analytics
- MCP
- AI Agents
- Advertising
- Inventory
token_bound: false
token_urls: []
---
