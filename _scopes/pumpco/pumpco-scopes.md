---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Pump Scopes
name_suffix: OAuth Scopes
note: Scopes as advertised in scopes_supported of the protected-resource metadata and in the MCP endpoint WWW-Authenticate challenge; descriptions of the OIDC scopes are the standard meanings, costs:read is interpreted from its name. No scopes reference page is published in the docs.
oauth_evidence: true
overview: 'Pump publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pump API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pump
provider_slug: pumpco
schemes: []
scope_count: 5
scope_names:
- openid
- profile
- email
- offline_access
- costs:read
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: OpenID Connect profile claims
  flows: []
  scope: profile
- description: OpenID Connect email claim
  flows: []
  scope: email
- description: refresh tokens
  flows: []
  scope: offline_access
- description: read access to Pump cost data (the only product scope advertised)
  flows: []
  scope: costs:read
slug: pumpco-scopes
source_filename: pumpco-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Pump OAuth scopes\ngenerated: '2026-12-23'\nmethod: probed\nsource: https://api.pump.co/.well-known/oauth-protected-resource\nauthorization_server: https://auth.pump.co/\nresource: https://api.pump.co/api/v1/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: OpenID Connect profile claims\n- name: email\n  description: OpenID Connect email claim\n- name: offline_access\n  description: refresh tokens\n- name: costs:read\n  description: read access to Pump cost data (the only product scope advertised)\nnote: Scopes as advertised in scopes_supported of the protected-resource metadata and in the MCP endpoint WWW-Authenticate challenge; descriptions of the OIDC scopes are the standard meanings, costs:read is interpreted from its name. No scopes reference page is published in the docs.\n"
source_yaml_url: https://artifacts.apis.io/pumpco/scopes/pumpco-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Cloud Cost Optimization
- FinOps
- LLM Gateway
- Inference
- Amazon Web Services
- Model Routing
- MCP
token_bound: false
token_urls: []
---
