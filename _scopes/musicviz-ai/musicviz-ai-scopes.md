---
authorization_urls: []
description: ''
docs: https://musicviz.ai/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MusicViz.ai Scopes
name_suffix: OAuth Scopes
note: Scopes as advertised in scopes_supported of both well-known documents; the docs describe the issued token as scoped to https://musicviz.ai/mcp alone.
oauth_evidence: true
overview: 'MusicViz.ai publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MusicViz.ai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MusicViz.ai
provider_slug: musicviz-ai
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
- description: Email address claim
  flows: []
  scope: email
- description: Refresh token so the client "renews by itself"
  flows: []
  scope: offline_access
slug: musicviz-ai-scopes
source_filename: musicviz-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://musicviz.ai/.well-known/oauth-protected-resource\n- https://musicviz.ai/.well-known/oauth-authorization-server\ndocs: https://musicviz.ai/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email address claim\n- name: offline_access\n  description: Refresh token so the client \"renews by itself\"\nnote: Scopes as advertised in scopes_supported of both well-known documents; the docs describe the issued token as scoped to https://musicviz.ai/mcp alone.\n"
source_yaml_url: https://artifacts.apis.io/musicviz-ai/scopes/musicviz-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Music
- Audio Visualization
- Video
- Generative AI
- Image Generation
- Album Art
- MCP
token_bound: false
token_urls: []
---
