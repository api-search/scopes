---
authorization_urls: []
description: ''
docs: https://docs.stewdio.ai/installation.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Stewdio Scopes
name_suffix: OAuth Scopes
note: Only the OIDC identity scopes the authorization server advertises; the docs publish no product-level permission scopes (File access follows organization/File sharing roles).
oauth_evidence: true
overview: 'Stewdio publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Stewdio API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Stewdio
provider_slug: stewdio
schemes: []
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
slug: stewdio-scopes
source_filename: stewdio-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://signin.stewdio.ai/.well-known/oauth-authorization-server\ndocs: https://docs.stewdio.ai/installation.md\nscopes:\n- name: email\n  source: scopes_supported\n- name: offline_access\n  source: scopes_supported\n- name: openid\n  source: scopes_supported\n- name: profile\n  source: scopes_supported\nnote: Only the OIDC identity scopes the authorization server advertises; the docs publish no product-level\n  permission scopes (File access follows organization/File sharing roles).\n"
source_yaml_url: https://artifacts.apis.io/stewdio/scopes/stewdio-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Motion Graphics
- MCP
- AI Assistant
- Video
- Design Tools
- Animation
token_bound: false
token_urls: []
---
