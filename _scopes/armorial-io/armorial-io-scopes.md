---
authorization_urls: []
description: ''
docs: https://armorial.io/docs/connect/other
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Armorial Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Armorial publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Armorial API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Armorial
provider_slug: armorial-io
schemes: []
scope_count: 5
scope_names:
- brands:read
- offline_access
- openid
- profile
- email
scopes:
- description: Read the published brands the connection was granted (the MCP server resource scope).
  flows: []
  scope: brands:read
- description: Issue rotating refresh tokens.
  flows: []
  scope: offline_access
- description: Listed in the authorization server metadata scopes_supported (OpenID Connect sign-in).
  flows: []
  scope: openid
- description: Listed in the authorization server metadata scopes_supported.
  flows: []
  scope: profile
- description: Listed in the authorization server metadata scopes_supported.
  flows: []
  scope: email
slug: armorial-io-scopes
source_filename: armorial-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Armorial OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://armorial.io/docs/connect/other\ndocs: https://armorial.io/docs/connect/other\nmetadata: https://mcp.armorial.io/.well-known/oauth-protected-resource/mcp\nscopes:\n- name: brands:read\n  description: Read the published brands the connection was granted (the MCP server resource scope).\n- name: offline_access\n  description: Issue rotating refresh tokens.\n- name: openid\n  description: Listed in the authorization server metadata scopes_supported (OpenID Connect sign-in).\n  source: https://app.armorial.io/.well-known/oauth-authorization-server\n- name: profile\n  description: Listed in the authorization server metadata scopes_supported.\n  source: https://app.armorial.io/.well-known/oauth-authorization-server\n- name: email\n  description: Listed in the authorization server metadata scopes_supported.\n  source: https://app.armorial.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/armorial-io/scopes/armorial-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Brand Management
- Brand Guidelines
- MCP
- AI Agents
- Design Tokens
- Marketing Agencies
token_bound: false
token_urls: []
---
