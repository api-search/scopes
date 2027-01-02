---
authorization_urls: []
description: ''
docs: https://photoanimation.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: PhotoAnimation.io Scopes
name_suffix: OAuth Scopes
note: 'scopes_supported from the protected-resource and authorization-server metadata; the MCP 401 challenge asks for scope="openid profile email". There are no resource-level scopes: the docs describe the token as limited to the user''s photos and jobs.'
oauth_evidence: true
overview: 'PhotoAnimation.io publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PhotoAnimation.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PhotoAnimation.io
provider_slug: photoanimation-io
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
- description: Basic profile (name).
  flows: []
  scope: profile
- description: Email address and email_verified claim.
  flows: []
  scope: email
- description: Refresh token so the connection renews itself.
  flows: []
  scope: offline_access
slug: photoanimation-io-scopes
source_filename: photoanimation-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://photoanimation.io/.well-known/oauth-protected-resource\n- https://photoanimation.io/.well-known/oauth-authorization-server\ndocs: https://photoanimation.io/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile (name).\n- name: email\n  description: Email address and email_verified claim.\n- name: offline_access\n  description: Refresh token so the connection renews itself.\nnote: 'scopes_supported from the protected-resource and authorization-server metadata; the MCP 401 challenge asks\n  for scope=\"openid profile email\". There are no resource-level scopes: the docs describe the token as limited to\n  the user''s photos and jobs.'\n"
source_yaml_url: https://artifacts.apis.io/photoanimation-io/scopes/photoanimation-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Photo Restoration
- Image Animation
- Artificial Intelligence
- Generative Video
- MCP
- Family History
token_bound: false
token_urls: []
---
