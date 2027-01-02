---
authorization_urls: []
description: ''
docs: https://aiedit.pictures/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: aiedit.pictures Scopes
name_suffix: OAuth Scopes
note: scopes_supported as served by the protected-resource and authorization-server metadata; the docs describe the token as limited to editing on the user account.
oauth_evidence: true
overview: 'aiedit.pictures publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the aiedit.pictures API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: aiedit.pictures
provider_slug: aiedit-pictures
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
- description: Profile claims (name)
  flows: []
  scope: profile
- description: Email address claims
  flows: []
  scope: email
- description: Refresh token for automatic renewal
  flows: []
  scope: offline_access
slug: aiedit-pictures-scopes
source_filename: aiedit-pictures-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://aiedit.pictures/.well-known/oauth-protected-resource\n- https://aiedit.pictures/.well-known/oauth-authorization-server\ndocs: https://aiedit.pictures/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Profile claims (name)\n- name: email\n  description: Email address claims\n- name: offline_access\n  description: Refresh token for automatic renewal\nnote: scopes_supported as served by the protected-resource and authorization-server metadata; the docs describe the token as limited to editing on the user account.\n"
source_yaml_url: https://artifacts.apis.io/aiedit-pictures/scopes/aiedit-pictures-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Image Editing
- Photo Editing
- Object Removal
- MCP
- Generative AI
token_bound: false
token_urls: []
---
