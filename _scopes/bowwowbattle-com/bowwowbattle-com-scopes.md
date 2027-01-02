---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: bowwowbattle.com Scopes
name_suffix: OAuth Scopes
note: Scopes are the OIDC identity scopes advertised in the protected-resource and authorization-server metadata; there are no product-level permission scopes. The MCP 401 challenge requests scope="openid profile email".
oauth_evidence: true
overview: 'bowwowbattle.com publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the bowwowbattle.com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: bowwowbattle.com
provider_slug: bowwowbattle-com
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile claims (name).
  flows: []
  scope: profile
- description: Email address and email_verified claims.
  flows: []
  scope: email
- description: Refresh token so the assistant's token renews itself.
  flows: []
  scope: offline_access
slug: bowwowbattle-com-scopes
source_filename: bowwowbattle-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://bowwowbattle.com/.well-known/oauth-protected-resource\n- https://bowwowbattle.com/.well-known/oauth-authorization-server\nnote: Scopes are the OIDC identity scopes advertised in the protected-resource and authorization-server metadata; there are no product-level permission scopes. The MCP 401 challenge requests scope=\"openid profile email\".\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email address and email_verified claims.\n- name: offline_access\n  description: Refresh token so the assistant's token renews itself.\n"
source_yaml_url: https://artifacts.apis.io/bowwowbattle-com/scopes/bowwowbattle-com-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Pets
- MCP
- Consumer
- Generative AI
token_bound: false
token_urls: []
---
