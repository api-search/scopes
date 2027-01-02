---
authorization_urls: []
description: ''
docs: https://aimusicanalyzer.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AIMusicAnalyzer.io Scopes
name_suffix: OAuth Scopes
note: Scopes are the OIDC identity scopes advertised in the protected-resource and authorization-server metadata for the MCP resource; the 401 challenge requests scope="openid profile email". No resource-specific permission scopes are published.
oauth_evidence: true
overview: 'AIMusicAnalyzer.io publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AIMusicAnalyzer.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AIMusicAnalyzer.io
provider_slug: aimusicanalyzer-io
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (advertised in scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims (advertised in scopes_supported).
  flows: []
  scope: profile
- description: Email address claims (advertised in scopes_supported).
  flows: []
  scope: email
- description: Refresh token so the MCP token renews on its own (advertised in scopes_supported).
  flows: []
  scope: offline_access
slug: aimusicanalyzer-io-scopes
source_filename: aimusicanalyzer-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://aimusicanalyzer.io/.well-known/oauth-protected-resource\n- https://aimusicanalyzer.io/.well-known/oauth-authorization-server\ndocs: https://aimusicanalyzer.io/mcp-server\nnote: Scopes are the OIDC identity scopes advertised in the protected-resource and authorization-server metadata for the MCP resource; the 401 challenge requests scope=\"openid profile email\". No resource-specific permission scopes are published.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (advertised in scopes_supported).\n- name: profile\n  description: Basic profile claims (advertised in scopes_supported).\n- name: email\n  description: Email address claims (advertised in scopes_supported).\n- name: offline_access\n  description: Refresh token so the MCP token renews on its own (advertised in scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/aimusicanalyzer-io/scopes/aimusicanalyzer-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Music
- DJ
- Audio Analysis
- Artificial Intelligence
- MCP
- Harmonic Mixing
token_bound: false
token_urls: []
---
