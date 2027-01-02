---
authorization_urls: []
description: ''
docs: https://aiflyer.org/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AIFlyer.org Scopes
name_suffix: OAuth Scopes
note: Only standard OIDC scopes are published; there are no product-specific permission scopes. The 401 challenge requests scope="openid profile email".
oauth_evidence: true
overview: 'AIFlyer.org publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AIFlyer.org API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AIFlyer.org
provider_slug: aiflyer-org
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (standard OIDC scope).
  flows: []
  scope: openid
- description: Standard OIDC profile claims (name).
  flows: []
  scope: profile
- description: Standard OIDC email claims (email, email_verified).
  flows: []
  scope: email
- description: Refresh token so the assistant connection refreshes by itself.
  flows: []
  scope: offline_access
slug: aiflyer-org-scopes
source_filename: aiflyer-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aiflyer.org/.well-known/oauth-protected-resource and https://aiflyer.org/.well-known/oauth-authorization-server\n  (scopes_supported, both HTTP 200)\ndocs: https://aiflyer.org/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (standard OIDC scope).\n- name: profile\n  description: Standard OIDC profile claims (name).\n- name: email\n  description: Standard OIDC email claims (email, email_verified).\n- name: offline_access\n  description: Refresh token so the assistant connection refreshes by itself.\nnote: Only standard OIDC scopes are published; there are no product-specific permission scopes. The 401 challenge\n  requests scope=\"openid profile email\".\n"
source_yaml_url: https://artifacts.apis.io/aiflyer-org/scopes/aiflyer-org-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Flyers
- Design
- Generative AI
- Printing
- MCP
- Image Generation
- Marketing
token_bound: false
token_urls: []
---
