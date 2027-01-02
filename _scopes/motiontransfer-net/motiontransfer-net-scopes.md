---
authorization_urls: []
description: ''
docs: https://motiontransfer.net/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: MotionTransfer.net Scopes
name_suffix: OAuth Scopes
note: Only identity scopes are advertised; no per-tool permission scopes are published. Descriptions are the standard OIDC meanings, not provider text.
oauth_evidence: true
overview: 'MotionTransfer.net publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MotionTransfer.net API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MotionTransfer.net
provider_slug: motiontransfer-net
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
- description: Email address and email_verified claim
  flows: []
  scope: email
- description: 'Refresh tokens (docs: "the token refreshes itself")'
  flows: []
  scope: offline_access
slug: motiontransfer-net-scopes
source_filename: motiontransfer-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: MotionTransfer.net OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://motiontransfer.net/.well-known/oauth-protected-resource\ndocs: https://motiontransfer.net/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile (name)\n- name: email\n  description: Email address and email_verified claim\n- name: offline_access\n  description: 'Refresh tokens (docs: \"the token refreshes itself\")'\nnote: Only identity scopes are advertised; no per-tool permission scopes are published. Descriptions are the standard\n  OIDC meanings, not provider text.\n"
source_yaml_url: https://artifacts.apis.io/motiontransfer-net/scopes/motiontransfer-net-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Motion Transfer
- Image Generation
- MCP
- Generative AI
token_bound: false
token_urls: []
---
