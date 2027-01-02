---
authorization_urls: []
description: ''
docs: https://storyvideo.ai/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Story Video Scopes
name_suffix: OAuth Scopes
note: scopes_supported as served by the protected-resource and authorization-server metadata; no finer-grained permission scopes are published.
oauth_evidence: true
overview: 'Story Video publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Story Video API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Story Video
provider_slug: storyvideo-ai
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
- description: Email address and verification state
  flows: []
  scope: email
- description: Refresh tokens so the assistant token renews itself
  flows: []
  scope: offline_access
slug: storyvideo-ai-scopes
source_filename: storyvideo-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://storyvideo.ai/.well-known/oauth-protected-resource\ndocs: https://storyvideo.ai/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile (name)\n- name: email\n  description: Email address and verification state\n- name: offline_access\n  description: Refresh tokens so the assistant token renews itself\nnote: scopes_supported as served by the protected-resource and authorization-server metadata; no finer-grained permission scopes are published.\n"
source_yaml_url: https://artifacts.apis.io/storyvideo-ai/scopes/storyvideo-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Video Generation
- Storytelling
- Children
- Text-to-Speech
- MCP
- Generative AI
token_bound: false
token_urls: []
---
