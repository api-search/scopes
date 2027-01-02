---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Audun Scopes
name_suffix: OAuth Scopes
note: scopes_supported from the published OAuth authorization-server metadata. Audun publishes no scopes reference page; descriptions are not published.
oauth_evidence: true
overview: 'Audun publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Audun API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Audun
provider_slug: audun
schemes: []
scope_count: 2
scope_names:
- creditor_mcp.read
- offline_access
scopes:
- description: ''
  flows: []
  scope: creditor_mcp.read
- description: ''
  flows: []
  scope: offline_access
slug: audun-scopes
source_filename: audun-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://audun.app/.well-known/oauth-authorization-server\nnote: scopes_supported from the published OAuth authorization-server metadata. Audun publishes no\n  scopes reference page; descriptions are not published.\nscopes:\n- name: creditor_mcp.read\n  description: null\n  note: Name implies read access for creditors via the Audun MCP server; no published description.\n- name: offline_access\n  description: null\n  note: Standard OIDC/OAuth scope requesting a refresh token (grant_types_supported includes refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/audun/scopes/audun-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Debt Collection
- Fintech
- Finance
- Artificial Intelligence
- AI Agents
- Norway
token_bound: false
token_urls: []
---
