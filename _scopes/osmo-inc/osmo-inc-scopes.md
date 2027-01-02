---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Osmo Scopes
name_suffix: OAuth Scopes
note: Scope names only; Osmo publishes no scope descriptions.
oauth_evidence: true
overview: 'Osmo publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Osmo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Osmo
provider_slug: osmo-inc
schemes: []
scope_count: 7
scope_names:
- projects:write
- energy:spend
- account:read
- openid
- profile
- email
- offline_access
scopes:
- description: ''
  flows: []
  scope: projects:write
- description: ''
  flows: []
  scope: energy:spend
- description: ''
  flows: []
  scope: account:read
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: osmo-inc-scopes
source_filename: osmo-inc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://studio.osmo.inc/.well-known/oauth-protected-resource and https://studio.osmo.inc/.well-known/oauth-authorization-server\n  (both HTTP 200)\nscopes:\n- name: projects:write\n  resource: https://studio.osmo.inc/mcp\n- name: energy:spend\n  resource: https://studio.osmo.inc/mcp\n- name: account:read\n  resource: https://studio.osmo.inc/mcp\n- name: openid\n  resource: authorization server\n- name: profile\n  resource: authorization server\n- name: email\n  resource: authorization server\n- name: offline_access\n  resource: authorization server\nnote: Scope names only; Osmo publishes no scope descriptions.\n"
source_yaml_url: https://artifacts.apis.io/osmo-inc/scopes/osmo-inc-scopes.yml
summary_line: 7 scopes
tags:
- Video
- Motion Graphics
- Artificial Intelligence
- Command Line Interface
- MCP
- Agent Skills
- Video Production
- Creative Tools
token_bound: false
token_urls: []
---
