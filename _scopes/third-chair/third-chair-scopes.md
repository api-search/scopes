---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Third Chair Scopes
name_suffix: OAuth Scopes
note: Scopes are as advertised by the MCP protected-resource document; descriptions are standard OIDC meanings plus Clerk naming, no Third Chair scope reference page is published.
oauth_evidence: true
overview: 'Third Chair publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Third Chair API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Third Chair
provider_slug: third-chair
schemes: []
scope_count: 5
scope_names:
- openid
- profile
- email
- user:org:read
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email claim
  flows: []
  scope: email
- description: Read the user's organization membership (Clerk scoped access); the connector derives the organization from sign-in
  flows: []
  scope: user:org:read
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: third-chair-scopes
source_filename: third-chair-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.usethirdchair.com/.well-known/oauth-protected-resource (scopes_supported)\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email claim\n- name: user:org:read\n  description: Read the user's organization membership (Clerk scoped access); the connector derives the organization from\n    sign-in\n- name: offline_access\n  description: Refresh tokens\ndocs: null\nnote: Scopes are as advertised by the MCP protected-resource document; descriptions are standard OIDC meanings plus Clerk\n  naming, no Third Chair scope reference page is published.\n"
source_yaml_url: https://artifacts.apis.io/third-chair/scopes/third-chair-scopes.yml
summary_line: 5 scopes
tags:
- Music IP Monitoring
- Copyright Enforcement
- Licensing
- Record Labels
- Music Publishers
- Investment Funds
- Distributor
- Artists
token_bound: false
token_urls: []
---
