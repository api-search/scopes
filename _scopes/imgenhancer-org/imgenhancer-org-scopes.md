---
authorization_urls: []
description: ''
docs: https://imgenhancer.org/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ImgEnhancer.org Scopes
name_suffix: OAuth Scopes
note: Only standard OpenID Connect scopes are advertised; there are no product-specific permission scopes. The 401 challenge requests scope="openid profile email".
oauth_evidence: true
overview: 'ImgEnhancer.org publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ImgEnhancer.org API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ImgEnhancer.org
provider_slug: imgenhancer-org
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (standard scope).
  flows: []
  scope: openid
- description: Basic profile claims (standard OIDC scope).
  flows: []
  scope: profile
- description: Email address claims (standard OIDC scope).
  flows: []
  scope: email
- description: Refresh token issuance (standard OIDC scope).
  flows: []
  scope: offline_access
slug: imgenhancer-org-scopes
source_filename: imgenhancer-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://imgenhancer.org/.well-known/oauth-protected-resource\n- https://imgenhancer.org/.well-known/oauth-authorization-server\ndocs: https://imgenhancer.org/mcp-server\nnote: Only standard OpenID Connect scopes are advertised; there are no product-specific permission scopes. The 401\n  challenge requests scope=\"openid profile email\".\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (standard scope).\n- name: profile\n  description: Basic profile claims (standard OIDC scope).\n- name: email\n  description: Email address claims (standard OIDC scope).\n- name: offline_access\n  description: Refresh token issuance (standard OIDC scope).\n"
source_yaml_url: https://artifacts.apis.io/imgenhancer-org/scopes/imgenhancer-org-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Image Enhancement
- Image Upscaling
- Artificial Intelligence
- Photo Restoration
- MCP
- Image
token_bound: false
token_urls: []
---
