---
authorization_urls: []
description: ''
docs: https://aimusicanalyzer.org/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AIMusicAnalyzer.org Scopes
name_suffix: OAuth Scopes
note: scopes_supported from the protected-resource and authorization-server metadata (both HTTP 200, 2026-12-24). The site documents no finer-grained permission scopes; access is per approved app to the whole MCP resource.
oauth_evidence: true
overview: 'AIMusicAnalyzer.org publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AIMusicAnalyzer.org API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AIMusicAnalyzer.org
provider_slug: aimusicanalyzer-org
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (requested in the MCP 401 WWW-Authenticate challenge).
  flows: []
  scope: openid
- description: The account's display name (requested in the MCP 401 challenge).
  flows: []
  scope: profile
- description: The account's email address (requested in the MCP 401 challenge).
  flows: []
  scope: email
- description: Refresh tokens; the docs say the token refreshes itself.
  flows: []
  scope: offline_access
slug: aimusicanalyzer-org-scopes
source_filename: aimusicanalyzer-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://aimusicanalyzer.org/.well-known/oauth-protected-resource\ndocs: https://aimusicanalyzer.org/mcp-server\nresource: https://aimusicanalyzer.org/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (requested in the MCP 401 WWW-Authenticate challenge).\n- name: profile\n  description: The account's display name (requested in the MCP 401 challenge).\n- name: email\n  description: The account's email address (requested in the MCP 401 challenge).\n- name: offline_access\n  description: Refresh tokens; the docs say the token refreshes itself.\nnote: scopes_supported from the protected-resource and authorization-server metadata (both HTTP 200, 2026-12-24).\n  The site documents no finer-grained permission scopes; access is per approved app to the whole MCP resource.\n"
source_yaml_url: https://artifacts.apis.io/aimusicanalyzer-org/scopes/aimusicanalyzer-org-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Music
- Audio Analysis
- Artificial Intelligence
- DJ Tools
- MCP
- BPM Detection
- Key Detection
token_bound: false
token_urls: []
---
