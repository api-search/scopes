---
authorization_urls: []
description: ''
docs: https://clipclip.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ClipClip Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ClipClip publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ClipClip API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ClipClip
provider_slug: clipclip-io
schemes: []
scope_count: 2
scope_names:
- clipclip
- offline_access
scopes:
- description: Access to the ClipClip account through the MCP server (the single scope in scopes_supported and the scope named in the 401 WWW-Authenticate challenge).
  flows: []
  scope: clipclip
- description: Refresh tokens (listed in the authorization server scopes_supported).
  flows: []
  scope: offline_access
slug: clipclip-io-scopes
source_filename: clipclip-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.clipclip.io/.well-known/oauth-authorization-server\n- https://mcp.clipclip.io/.well-known/oauth-protected-resource\ndocs: https://clipclip.io/mcp\nscopes:\n- name: clipclip\n  description: Access to the ClipClip account through the MCP server (the single scope in scopes_supported and the scope named\n    in the 401 WWW-Authenticate challenge).\n- name: offline_access\n  description: Refresh tokens (listed in the authorization server scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/clipclip-io/scopes/clipclip-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Roblox
- Game Marketing
- Video
- Advertising
- MCP
- Artificial Intelligence
- Social Media
token_bound: false
token_urls: []
---
