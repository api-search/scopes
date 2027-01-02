---
authorization_urls: []
description: ''
docs: https://www.breakthroughsales.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Breakthrough Scopes
name_suffix: OAuth Scopes
note: Identity scopes only, read from scopes_supported in the served protected-resource metadata and the WWW-Authenticate challenge; authorization inside Breakthrough is per organization, decided by the customer admin.
oauth_evidence: true
overview: 'Breakthrough publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Breakthrough API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Breakthrough
provider_slug: breakthroughsales-io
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
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email claim
  flows: []
  scope: email
- description: Refresh token issuance
  flows: []
  scope: offline_access
slug: breakthroughsales-io-scopes
source_filename: breakthroughsales-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.breakthroughsales.io/.well-known/oauth-protected-resource/mcp\ndocs: https://www.breakthroughsales.io/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email claim\n- name: offline_access\n  description: Refresh token issuance\nnote: Identity scopes only, read from scopes_supported in the served protected-resource metadata and the WWW-Authenticate\n  challenge; authorization inside Breakthrough is per organization, decided by the customer admin.\n"
source_yaml_url: https://artifacts.apis.io/breakthroughsales-io/scopes/breakthroughsales-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Sales
- Sales Enablement
- Sales Playbooks
- Conversation Intelligence
- MCP
- Artificial Intelligence
- Revenue Operations
token_bound: false
token_urls: []
---
