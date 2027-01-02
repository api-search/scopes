---
authorization_urls: []
description: ''
docs: https://motiongraphics.tv/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MotionGraphics.tv Scopes
name_suffix: OAuth Scopes
note: scopes_supported as published in the protected-resource and authorization-server metadata; the 401 challenge on /mcp requests scope="openid profile email". No product-level permission scopes are published.
oauth_evidence: true
overview: 'MotionGraphics.tv publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MotionGraphics.tv API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MotionGraphics.tv
provider_slug: motiongraphics-tv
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
- description: Basic profile (name)
  flows: []
  scope: profile
- description: Email address and verification status
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: motiongraphics-tv-scopes
source_filename: motiongraphics-tv-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://motiongraphics.tv/.well-known/oauth-protected-resource\ndocs: https://motiongraphics.tv/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile (name)\n- name: email\n  description: Email address and verification status\n- name: offline_access\n  description: Refresh tokens\nnote: scopes_supported as published in the protected-resource and authorization-server metadata; the 401 challenge\n  on /mcp requests scope=\"openid profile email\". No product-level permission scopes are published.\n"
source_yaml_url: https://artifacts.apis.io/motiongraphics-tv/scopes/motiongraphics-tv-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Motion Graphics
- Video
- Generative AI
- MCP
- Animation
- Video Editing
token_bound: false
token_urls: []
---
