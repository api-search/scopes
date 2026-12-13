---
authorization_urls: []
description: ''
docs: https://dashboard.ascenix.co/settings
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ascenix Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Ascenix publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ascenix API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ascenix
provider_slug: ascenix
schemes: []
scope_count: 5
scope_names:
- dashboard.read
- dashboard.write
- openid
- email
- profile
scopes:
- description: Advertised in scopes_supported; meaning not documented publicly.
  flows: []
  scope: dashboard.read
- description: Advertised in scopes_supported; meaning not documented publicly.
  flows: []
  scope: dashboard.write
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: OpenID Connect email claim.
  flows: []
  scope: email
- description: OpenID Connect profile claims.
  flows: []
  scope: profile
slug: ascenix-scopes
source_filename: ascenix-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://dashboard.ascenix.co/.well-known/oauth-protected-resource\ndocs: https://dashboard.ascenix.co/settings\nscopes:\n- name: dashboard.read\n  resource: https://dashboard.ascenix.co/mcp\n  description: Advertised in scopes_supported; meaning not documented publicly.\n- name: dashboard.write\n  resource: https://dashboard.ascenix.co/mcp\n  description: Advertised in scopes_supported; meaning not documented publicly.\n- name: openid\n  description: OpenID Connect sign-in.\n- name: email\n  description: OpenID Connect email claim.\n- name: profile\n  description: OpenID Connect profile claims.\n"
source_yaml_url: https://artifacts.apis.io/ascenix/scopes/ascenix-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Senior Care
- Long-Term Care
- Healthcare
- Compliance
- Electronic Health Records
- MCP
- Artificial Intelligence
token_bound: false
token_urls: []
---
