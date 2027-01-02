---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: immut Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'immut publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the immut API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: immut
provider_slug: immut-io
schemes: []
scope_count: 3
scope_names:
- founder
- offline_access
- investor
scopes:
- description: Acts for one founder account through the immut connector (scopes_supported on the app.immut.io authorization server).
  flows: []
  scope: founder
- description: Issues a refresh token (30 days, rotated on each use per the docs).
  flows: []
  scope: offline_access
- description: Acts for one investor through the immut MCP server for investors (scopes_supported on its protected-resource metadata).
  flows: []
  scope: investor
slug: immut-io-scopes
source_filename: immut-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.immut.io/.well-known/oauth-authorization-server\n- https://investors.immut.io/.well-known/oauth-protected-resource/deck/ai/connect/mcp\nscopes:\n- name: founder\n  description: Acts for one founder account through the immut connector (scopes_supported on the app.immut.io authorization server).\n  server: https://app.immut.io\n- name: offline_access\n  description: Issues a refresh token (30 days, rotated on each use per the docs).\n  server: https://app.immut.io\n- name: investor\n  description: Acts for one investor through the immut MCP server for investors (scopes_supported on its protected-resource metadata).\n  server: https://investors.immut.io/deck/ai\n"
source_yaml_url: https://artifacts.apis.io/immut-io/scopes/immut-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Fundraising
- Pitch Decks
- Investor
- Startups
- MCP
- Artificial Intelligence
- Venture Capital
token_bound: false
token_urls: []
---
