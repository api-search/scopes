---
authorization_urls: []
description: ''
docs: https://www.lenko.io/ai
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Lenko Scopes
name_suffix: OAuth Scopes
note: The resource advertises only identity scopes; no per-capability (read/write) scopes are published.
oauth_evidence: true
overview: 'Lenko publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Lenko API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Lenko
provider_slug: lenko-io
schemes: []
scope_count: 3
scope_names:
- profile
- email
- offline_access
scopes:
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: lenko-io-scopes
source_filename: lenko-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.lenko.io/.well-known/oauth-protected-resource\ndocs: https://www.lenko.io/ai\nscopes:\n- name: profile\n  resource: https://api.lenko.io/mcp\n  source: oauth-protected-resource scopes_supported\n- name: email\n  resource: https://api.lenko.io/mcp\n  source: oauth-protected-resource scopes_supported\n- name: offline_access\n  resource: https://api.lenko.io/mcp\n  source: oauth-protected-resource scopes_supported\nauthorization_server_scopes:\n  source: https://clerk.lenko.io/.well-known/oauth-authorization-server\n  scopes: [openid, profile, email, public_metadata, private_metadata, offline_access]\nnote: The resource advertises only identity scopes; no per-capability (read/write) scopes are published.\n"
source_yaml_url: https://artifacts.apis.io/lenko-io/scopes/lenko-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Bookmarks
- Design
- Collection
- MCP
- Productivity
- Browser Extension
token_bound: false
token_urls: []
---
