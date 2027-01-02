---
authorization_urls: []
description: ''
docs: https://ermy.io/support/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ermy Scopes
name_suffix: OAuth Scopes
note: Scopes are the authorization server's advertised scopes_supported; Ermy publishes no product-specific scope reference.
oauth_evidence: true
overview: 'Ermy publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ermy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ermy
provider_slug: ermy-io
schemes: []
scope_count: 5
scope_names:
- openid
- profile
- email
- phone
- offline_access
scopes:
- description: OpenID Connect sign-in (scopes_supported in the authorization server metadata)
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email address claims
  flows: []
  scope: email
- description: Phone number claims
  flows: []
  scope: phone
- description: Refresh token issuance
  flows: []
  scope: offline_access
slug: ermy-io-scopes
source_filename: ermy-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://drdufsywjuximglgtvet.supabase.co/.well-known/oauth-authorization-server/auth/v1\ndocs: https://ermy.io/support/\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in the authorization server metadata)\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email address claims\n- name: phone\n  description: Phone number claims\n- name: offline_access\n  description: Refresh token issuance\nnote: Scopes are the authorization server's advertised scopes_supported; Ermy publishes no product-specific scope reference.\n"
source_yaml_url: https://artifacts.apis.io/ermy-io/scopes/ermy-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Education
- Language Learning
- MCP
- EdTech
- OAuth
token_bound: false
token_urls: []
---
