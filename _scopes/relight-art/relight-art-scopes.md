---
authorization_urls: []
description: ''
docs: https://relight.art/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Relight Scopes
name_suffix: OAuth Scopes
note: Scopes are the OIDC identity scopes advertised by the protected-resource and authorization-server metadata; Relight documents no fine-grained resource scopes. The 401 challenge on /mcp requests scope="openid profile email".
oauth_evidence: true
overview: 'Relight publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Relight API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Relight
provider_slug: relight-art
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
- description: Basic profile (name)
  flows: []
  scope: profile
- description: Account email address
  flows: []
  scope: email
- description: Refresh token so the client can renew access
  flows: []
  scope: offline_access
slug: relight-art-scopes
source_filename: relight-art-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://relight.art/.well-known/oauth-protected-resource\n- https://relight.art/.well-known/oauth-authorization-server\ndocs: https://relight.art/mcp-server\nnote: Scopes are the OIDC identity scopes advertised by the protected-resource and authorization-server metadata;\n  Relight documents no fine-grained resource scopes. The 401 challenge on /mcp requests scope=\"openid profile email\".\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile (name)\n- name: email\n  description: Account email address\n- name: offline_access\n  description: Refresh token so the client can renew access\n"
source_yaml_url: https://artifacts.apis.io/relight-art/scopes/relight-art-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Image Editing
- Photo Relighting
- Generative AI
- MCP
- Photography
token_bound: false
token_urls: []
---
