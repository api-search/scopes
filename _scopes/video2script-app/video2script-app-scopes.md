---
authorization_urls: []
description: ''
docs: https://video2script.app/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Video2Script Scopes
name_suffix: OAuth Scopes
note: Scopes as listed in scopes_supported of the protected-resource and authorization-server metadata. The MCP 401 challenge requests scope="openid profile email". The docs describe the token as scoped to the resource https://video2script.app/mcp rather than by fine-grained permissions.
oauth_evidence: true
overview: 'Video2Script publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Video2Script API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Video2Script
provider_slug: video2script-app
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile (name, picture) of the signed-in account.
  flows: []
  scope: profile
- description: The account email address.
  flows: []
  scope: email
- description: Refresh token so the client's token "renews on its own".
  flows: []
  scope: offline_access
slug: video2script-app-scopes
source_filename: video2script-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://video2script.app/.well-known/oauth-protected-resource\ndocs: https://video2script.app/mcp-server\nnote: Scopes as listed in scopes_supported of the protected-resource and authorization-server metadata. The MCP 401 challenge requests scope=\"openid profile email\". The docs describe the token as scoped to the resource https://video2script.app/mcp rather than by fine-grained permissions.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile (name, picture) of the signed-in account.\n- name: email\n  description: The account email address.\n- name: offline_access\n  description: Refresh token so the client's token \"renews on its own\".\n"
source_yaml_url: https://artifacts.apis.io/video2script-app/scopes/video2script-app-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Video
- Artificial Intelligence
- Scripts
- Transcription
- MCP
- Content Creation
token_bound: false
token_urls: []
---
