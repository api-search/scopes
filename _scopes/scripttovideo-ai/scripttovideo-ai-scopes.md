---
authorization_urls: []
description: ''
docs: https://scripttovideo.ai/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Script to Video Scopes
name_suffix: OAuth Scopes
note: scopes_supported as served in the protected-resource and authorization-server metadata; these are identity (OIDC) scopes, there are no per-resource permission scopes. The MCP 401 challenge requests scope="openid profile email".
oauth_evidence: true
overview: 'Script to Video publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Script to Video API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Script to Video
provider_slug: scripttovideo-ai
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
- description: Basic profile claims (name).
  flows: []
  scope: profile
- description: Email address and email_verified claims.
  flows: []
  scope: email
- description: Refresh tokens so the client token renews itself.
  flows: []
  scope: offline_access
slug: scripttovideo-ai-scopes
source_filename: scripttovideo-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://scripttovideo.ai/.well-known/oauth-protected-resource\n- https://scripttovideo.ai/.well-known/oauth-authorization-server\ndocs: https://scripttovideo.ai/mcp-server\nnote: scopes_supported as served in the protected-resource and authorization-server metadata; these are identity (OIDC) scopes, there are no per-resource permission scopes. The MCP 401 challenge requests scope=\"openid profile email\".\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email address and email_verified claims.\n- name: offline_access\n  description: Refresh tokens so the client token renews itself.\n"
source_yaml_url: https://artifacts.apis.io/scripttovideo-ai/scopes/scripttovideo-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Video Generation
- Artificial Intelligence
- Narration
- MCP
- Captions
token_bound: false
token_urls: []
---
