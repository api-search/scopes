---
authorization_urls: []
description: ''
docs: https://aico.works/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: aico.works Scopes
name_suffix: OAuth Scopes
note: Scopes are the OIDC scopes listed in scopes_supported of the published protected-resource and authorization-server metadata; the MCP 401 challenge requests scope="openid profile email". No product-level permission scopes are documented.
oauth_evidence: true
overview: 'aico.works publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the aico.works API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: aico.works
provider_slug: aico-works
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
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
slug: aico-works-scopes
source_filename: aico-works-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://aico.works/.well-known/oauth-protected-resource\n- https://aico.works/.well-known/oauth-authorization-server\ndocs: https://aico.works/mcp-server\nscopes:\n- name: openid\n  source: scopes_supported\n- name: profile\n  source: scopes_supported\n- name: email\n  source: scopes_supported\n- name: offline_access\n  source: scopes_supported\nnote: Scopes are the OIDC scopes listed in scopes_supported of the published protected-resource and authorization-server\n  metadata; the MCP 401 challenge requests scope=\"openid profile email\". No product-level permission scopes are\n  documented.\n"
source_yaml_url: https://artifacts.apis.io/aico-works/scopes/aico-works-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Assistant
- Artificial Intelligence
- MCP
- Research
- Reporting
- Productivity
- Automation
token_bound: false
token_urls: []
---
