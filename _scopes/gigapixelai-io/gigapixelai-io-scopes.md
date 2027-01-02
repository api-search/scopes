---
authorization_urls: []
description: ''
docs: https://gigapixelai.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GigapixelAI.io Scopes
name_suffix: OAuth Scopes
note: Scopes are identity scopes only; the provider publishes no per-tool or per-resource permission scopes. The 401 challenge on /mcp requests scope "openid profile email".
oauth_evidence: true
overview: 'GigapixelAI.io publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GigapixelAI.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GigapixelAI.io
provider_slug: gigapixelai-io
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (listed in scopes_supported).
  flows: []
  scope: openid
- description: The user's profile claims (name) (listed in scopes_supported).
  flows: []
  scope: profile
- description: The user's email and email_verified claims (listed in scopes_supported).
  flows: []
  scope: email
- description: Refresh token so the MCP connection renews itself (listed in scopes_supported; the docs say the token renews by itself).
  flows: []
  scope: offline_access
slug: gigapixelai-io-scopes
source_filename: gigapixelai-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://gigapixelai.io/.well-known/oauth-protected-resource\n- https://gigapixelai.io/.well-known/oauth-authorization-server\ndocs: https://gigapixelai.io/mcp-server\nresource: https://gigapixelai.io/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (listed in scopes_supported).\n- name: profile\n  description: The user's profile claims (name) (listed in scopes_supported).\n- name: email\n  description: The user's email and email_verified claims (listed in scopes_supported).\n- name: offline_access\n  description: Refresh token so the MCP connection renews itself (listed in scopes_supported; the docs say the token renews by itself).\nnote: Scopes are identity scopes only; the provider publishes no per-tool or per-resource permission scopes. The 401 challenge on /mcp requests scope \"openid profile email\".\n"
source_yaml_url: https://artifacts.apis.io/gigapixelai-io/scopes/gigapixelai-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Image Processing
- Image Upscaling
- Artificial Intelligence
- MCP
- Photography
- OAuth
token_bound: false
token_urls: []
---
