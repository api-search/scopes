---
authorization_urls: []
description: ''
docs: https://aiimagine.ai/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AIImagine Scopes
name_suffix: OAuth Scopes
note: Scopes are identity-level OpenID scopes advertised by the MCP authorization server; the docs describe consent as allowing "that single assistant" access to the account, with no finer-grained permission scopes published.
oauth_evidence: true
overview: 'AIImagine publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AIImagine API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AIImagine
provider_slug: aiimagine-ai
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
- description: Email address and verification status.
  flows: []
  scope: email
- description: Refresh token so the assistant's token renews itself.
  flows: []
  scope: offline_access
slug: aiimagine-ai-scopes
source_filename: aiimagine-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aiimagine.ai/.well-known/oauth-authorization-server\n- https://aiimagine.ai/.well-known/oauth-protected-resource\ndocs: https://aiimagine.ai/mcp-server\nnote: Scopes are identity-level OpenID scopes advertised by the MCP authorization server; the docs describe consent as allowing \"that single assistant\" access to the account, with no finer-grained permission scopes published.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile (name).\n- name: email\n  description: Email address and verification status.\n- name: offline_access\n  description: Refresh token so the assistant's token renews itself.\n"
source_yaml_url: https://artifacts.apis.io/aiimagine-ai/scopes/aiimagine-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Fantasy Maps
- Image Generation
- Generative AI
- Tabletop Gaming
- Worldbuilding
- MCP
token_bound: false
token_urls: []
---
