---
authorization_urls: []
description: ''
docs: https://aimindmap.org/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AIMindMap.org Scopes
name_suffix: OAuth Scopes
note: scopes_supported read from the protected-resource and authorization-server metadata (both HTTP 200). The 401 challenge on /mcp requests scope="openid profile email". Descriptions are the standard OIDC meanings; the docs publish no per-scope reference.
oauth_evidence: true
overview: 'AIMindMap.org publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AIMindMap.org API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AIMindMap.org
provider_slug: aimindmap-org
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
- description: Display name
  flows: []
  scope: profile
- description: Account email address
  flows: []
  scope: email
- description: Refresh token so the client refreshes by itself
  flows: []
  scope: offline_access
slug: aimindmap-org-scopes
source_filename: aimindmap-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://aimindmap.org/.well-known/oauth-protected-resource\ndocs: https://aimindmap.org/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Display name\n- name: email\n  description: Account email address\n- name: offline_access\n  description: Refresh token so the client refreshes by itself\nnote: scopes_supported read from the protected-resource and authorization-server metadata (both HTTP 200). The 401 challenge on /mcp requests scope=\"openid profile email\". Descriptions are the standard OIDC meanings; the docs publish no per-scope reference.\n"
source_yaml_url: https://artifacts.apis.io/aimindmap-org/scopes/aimindmap-org-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Mind Mapping
- MCP
- Productivity
- Knowledge Management
- Education
- OAuth
token_bound: false
token_urls: []
---
