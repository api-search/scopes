---
authorization_urls: []
description: ''
docs: https://video2videoai.com/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Video2Video AI Scopes
name_suffix: OAuth Scopes
note: The docs describe the consent as letting the client "start renders, read your renders and balance"; no finer-grained resource scopes are published. The 401 challenge requests scope="openid profile email".
oauth_evidence: true
overview: 'Video2Video AI publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Video2Video AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Video2Video AI
provider_slug: video2videoai-com
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (scopes_supported in the protected-resource and authorization-server metadata).
  flows: []
  scope: openid
- description: Basic profile claims (name).
  flows: []
  scope: profile
- description: Email address and email_verified claims.
  flows: []
  scope: email
- description: Refresh token; the docs say the token renews itself for up to 30 days of use.
  flows: []
  scope: offline_access
slug: video2videoai-com-scopes
source_filename: video2videoai-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://video2videoai.com/.well-known/oauth-protected-resource\n- https://video2videoai.com/.well-known/oauth-authorization-server\n- https://video2videoai.com/mcp-server\ndocs: https://video2videoai.com/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in the protected-resource and authorization-server metadata).\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email address and email_verified claims.\n- name: offline_access\n  description: Refresh token; the docs say the token renews itself for up to 30 days of use.\nnote: The docs describe the consent as letting the client \"start renders, read your renders and balance\"; no finer-grained\n  resource scopes are published. The 401 challenge requests scope=\"openid profile email\".\n"
source_yaml_url: https://artifacts.apis.io/video2videoai-com/scopes/video2videoai-com-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Video
- Video Generation
- Image Generation
- Generative AI
- MCP
- Creative Tools
token_bound: false
token_urls: []
---
