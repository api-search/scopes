---
authorization_urls: []
description: ''
docs: https://relightai.net/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: relightai.net Scopes
name_suffix: OAuth Scopes
note: Scopes from the served protected-resource and authorization-server metadata; tokens are scoped to the resource https://relightai.net/mcp.
oauth_evidence: true
overview: 'relightai.net publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the relightai.net API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: relightai.net
provider_slug: relightai-net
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
- description: Basic profile claims (name)
  flows: []
  scope: profile
- description: Email address claims (email, email_verified)
  flows: []
  scope: email
- description: Refresh tokens; the setup guide says the token renews itself and can be revoked at any time
  flows: []
  scope: offline_access
slug: relightai-net-scopes
source_filename: relightai-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://relightai.net/.well-known/oauth-protected-resource\ndocs: https://relightai.net/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims (name)\n- name: email\n  description: Email address claims (email, email_verified)\n- name: offline_access\n  description: Refresh tokens; the setup guide says the token renews itself and can be revoked at any time\nnote: Scopes from the served protected-resource and authorization-server metadata; tokens are scoped to the resource https://relightai.net/mcp.\n"
source_yaml_url: https://artifacts.apis.io/relightai-net/scopes/relightai-net-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Product Photography
- E-Commerce
- MCP
- Photo Editing
token_bound: false
token_urls: []
---
