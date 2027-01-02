---
authorization_urls: []
description: ''
docs: https://aimediasuite.com/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AI Media Suite Scopes
name_suffix: OAuth Scopes
note: Scopes are identity scopes only; the docs state a token works for https://aimediasuite.com/mcp and nothing else. No per-tool permission scopes are published.
oauth_evidence: true
overview: 'AI Media Suite publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AI Media Suite API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AI Media Suite
provider_slug: aimediasuite-com
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (requested in the 401 WWW-Authenticate challenge).
  flows: []
  scope: openid
- description: Display name (claims_supported includes name).
  flows: []
  scope: profile
- description: Email address and email_verified claims.
  flows: []
  scope: email
- description: Refresh token; the MCP setup page says refresh is automatic and revocable from Settings.
  flows: []
  scope: offline_access
slug: aimediasuite-com-scopes
source_filename: aimediasuite-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aimediasuite.com/.well-known/oauth-protected-resource\n- https://aimediasuite.com/.well-known/oauth-authorization-server\ndocs: https://aimediasuite.com/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (requested in the 401 WWW-Authenticate challenge).\n- name: profile\n  description: Display name (claims_supported includes name).\n- name: email\n  description: Email address and email_verified claims.\n- name: offline_access\n  description: Refresh token; the MCP setup page says refresh is automatic and revocable from Settings.\nnote: Scopes are identity scopes only; the docs state a token works for https://aimediasuite.com/mcp and nothing else. No per-tool permission scopes are published.\n"
source_yaml_url: https://artifacts.apis.io/aimediasuite-com/scopes/aimediasuite-com-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Video Generation
- Voice
- Text-to-Speech
- Media
- MCP
token_bound: false
token_urls: []
---
