---
authorization_urls: []
description: ''
docs: https://guestlogic.ai/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Guest Logic Scopes
name_suffix: OAuth Scopes
note: scopes_supported as served in the protected-resource metadata; access within a company is decided by the signed-in person's own login, not by scopes ("what your own login can see").
oauth_evidence: true
overview: 'Guest Logic publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Guest Logic API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Guest Logic
provider_slug: guestlogic-ai
schemes: []
scope_count: 3
scope_names:
- openid
- email
- profile
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: The signed-in person's e-mail
  flows: []
  scope: email
- description: The signed-in person's profile
  flows: []
  scope: profile
slug: guestlogic-ai-scopes
source_filename: guestlogic-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://guestlogic.ai/.well-known/oauth-protected-resource\ndocs: https://guestlogic.ai/connect\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: email\n  description: The signed-in person's e-mail\n- name: profile\n  description: The signed-in person's profile\nnote: scopes_supported as served in the protected-resource metadata; access within a company is decided by the signed-in person's own login, not by scopes (\"what your own login can see\").\n"
source_yaml_url: https://artifacts.apis.io/guestlogic-ai/scopes/guestlogic-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Hospitality
- Hotels
- Property Management System
- MCP
- Travel
- Reservations
- AI Agents
token_bound: false
token_urls: []
---
