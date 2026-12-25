---
authorization_urls: []
description: ''
docs: https://capitalsignal.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Capital Signal Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Capital Signal publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Capital Signal API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Capital Signal
provider_slug: capitalsignal-io
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Access to the Capital Signal MCP server (the only scope listed in the protected-resource metadata scopes_supported).
  flows: []
  scope: mcp
- description: Listed in the authorization server's scopes_supported; standard scope for refresh tokens (grant_types_supported includes refresh_token). Not described further in the docs.
  flows: []
  scope: offline_access
slug: capitalsignal-io-scopes
source_filename: capitalsignal-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://capitalsignal.io/.well-known/oauth-protected-resource\n- https://capitalsignal.io/.well-known/oauth-authorization-server\ndocs: https://capitalsignal.io/docs\nscopes:\n- name: mcp\n  description: Access to the Capital Signal MCP server (the only scope listed in the protected-resource metadata scopes_supported).\n- name: offline_access\n  description: Listed in the authorization server's scopes_supported; standard scope for refresh tokens (grant_types_supported includes refresh_token). Not described further in the docs.\n"
source_yaml_url: https://artifacts.apis.io/capitalsignal-io/scopes/capitalsignal-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Financial Data
- ASX
- Stock Market
- Company Announcements
- Investment Research
- MCP
- Australia
token_bound: false
token_urls: []
---
