---
authorization_urls: []
description: ''
docs: https://upscayl.co/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: upscayl.co Scopes
name_suffix: OAuth Scopes
note: Scopes as advertised in the protected-resource metadata (scopes_supported) for the resource https://upscayl.co/mcp. The anonymous 401 challenge from the MCP endpoint requests scope="openid profile email". No per-tool permission scopes are published; one token covers every MCP tool.
oauth_evidence: true
overview: 'upscayl.co publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the upscayl.co API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: upscayl.co
provider_slug: upscayl-co
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (identity of the upscayl.co account).
  flows: []
  scope: openid
- description: Account profile claims (name).
  flows: []
  scope: profile
- description: Account email and email_verified claims.
  flows: []
  scope: email
- description: Refresh token so the client can renew access without a new sign-in.
  flows: []
  scope: offline_access
slug: upscayl-co-scopes
source_filename: upscayl-co-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://upscayl.co/.well-known/oauth-protected-resource\n- https://upscayl.co/.well-known/oauth-authorization-server\ndocs: https://upscayl.co/mcp-server\nnote: Scopes as advertised in the protected-resource metadata (scopes_supported) for the resource https://upscayl.co/mcp.\n  The anonymous 401 challenge from the MCP endpoint requests scope=\"openid profile email\". No per-tool\n  permission scopes are published; one token covers every MCP tool.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (identity of the upscayl.co account).\n- name: profile\n  description: Account profile claims (name).\n- name: email\n  description: Account email and email_verified claims.\n- name: offline_access\n  description: Refresh token so the client can renew access without a new sign-in.\n"
source_yaml_url: https://artifacts.apis.io/upscayl-co/scopes/upscayl-co-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Image Processing
- Image Upscaling
- Artificial Intelligence
- MCP
- OAuth
token_bound: false
token_urls: []
---
