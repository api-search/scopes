---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Champ Scopes
name_suffix: OAuth Scopes
note: Scope names are read verbatim from the served discovery documents; Champ publishes no scope reference describing them, so descriptions are left null.
oauth_evidence: true
overview: 'Champ publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Champ API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Champ
provider_slug: trychamp-co
schemes: []
scope_count: 5
scope_names:
- mcp:read
- mcp:write
- mcp:admin
- openid
- email
scopes:
- description: ''
  flows: []
  scope: mcp:read
- description: ''
  flows: []
  scope: mcp:write
- description: ''
  flows: []
  scope: mcp:admin
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: email
slug: trychamp-co-scopes
source_filename: trychamp-co-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.trychamp.co/.well-known/oauth-protected-resource\n- https://app.trychamp.co/.well-known/oauth-authorization-server\ndocs: null\napplies_to: https://app.trychamp.co/mcp\nscopes:\n- name: mcp:read\n  description: null\n  advertised_in: [oauth-protected-resource, oauth-authorization-server]\n- name: mcp:write\n  description: null\n  advertised_in: [oauth-protected-resource, oauth-authorization-server]\n- name: mcp:admin\n  description: null\n  advertised_in: [oauth-protected-resource, oauth-authorization-server]\n- name: openid\n  description: null\n  advertised_in: [oauth-authorization-server]\n- name: email\n  description: null\n  advertised_in: [oauth-authorization-server]\nnote: Scope names are read verbatim from the served discovery documents; Champ publishes no scope reference describing them, so descriptions are left null.\n"
source_yaml_url: https://artifacts.apis.io/trychamp-co/scopes/trychamp-co-scopes.yml
summary_line: 5 scopes
tags:
- Company
- AI SDR
- Sales
- Sales Automation
- Outbound Email
- Lead Generation
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
