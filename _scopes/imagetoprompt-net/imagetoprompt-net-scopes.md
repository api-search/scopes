---
authorization_urls: []
description: ''
docs: https://imagetoprompt.net/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Image to Prompt Scopes
name_suffix: OAuth Scopes
note: The 401 challenge from https://imagetoprompt.net/mcp requests scope="openid profile email". No product-level permission scopes are published.
oauth_evidence: true
overview: 'Image to Prompt publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Image to Prompt API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Image to Prompt
provider_slug: imagetoprompt-net
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (advertised in scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims such as name (advertised in scopes_supported).
  flows: []
  scope: profile
- description: Email claims (email, email_verified) (advertised in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (refresh_token grant advertised).
  flows: []
  scope: offline_access
slug: imagetoprompt-net-scopes
source_filename: imagetoprompt-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://imagetoprompt.net/.well-known/oauth-protected-resource\ndocs: https://imagetoprompt.net/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (advertised in scopes_supported).\n- name: profile\n  description: Basic profile claims such as name (advertised in scopes_supported).\n- name: email\n  description: Email claims (email, email_verified) (advertised in scopes_supported).\n- name: offline_access\n  description: Refresh tokens (refresh_token grant advertised).\nnote: The 401 challenge from https://imagetoprompt.net/mcp requests scope=\"openid profile email\". No product-level permission scopes are published.\n"
source_yaml_url: https://artifacts.apis.io/imagetoprompt-net/scopes/imagetoprompt-net-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Prompts
- Computer Vision
- MCP
- Alt Text
token_bound: false
token_urls: []
---
