---
authorization_urls: []
description: ''
docs: https://transparent-background.com/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Transparent-Background.com Scopes
name_suffix: OAuth Scopes
note: Scopes are the OpenID Connect standard set advertised by the MCP server's protected-resource and authorization-server metadata; the 401 challenge on /mcp requests scope="openid profile email". No product-specific permission scopes are published.
oauth_evidence: true
overview: 'Transparent-Background.com publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Transparent-Background.com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Transparent-Background.com
provider_slug: transparent-background-com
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
- description: Basic profile claims such as name (standard OIDC scope).
  flows: []
  scope: profile
- description: Email address and email_verified claims (standard OIDC scope).
  flows: []
  scope: email
- description: Refresh token so the assistant's token renews itself (standard scope).
  flows: []
  scope: offline_access
slug: transparent-background-com-scopes
source_filename: transparent-background-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://transparent-background.com/.well-known/oauth-protected-resource\n- https://transparent-background.com/.well-known/oauth-authorization-server\ndocs: https://transparent-background.com/mcp-server\nnote: Scopes are the OpenID Connect standard set advertised by the MCP server's protected-resource and authorization-server metadata; the 401 challenge on /mcp requests scope=\"openid profile email\". No product-specific permission scopes are published.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (standard scope).\n- name: profile\n  description: Basic profile claims such as name (standard OIDC scope).\n- name: email\n  description: Email address and email_verified claims (standard OIDC scope).\n- name: offline_access\n  description: Refresh token so the assistant's token renews itself (standard scope).\n"
source_yaml_url: https://artifacts.apis.io/transparent-background-com/scopes/transparent-background-com-scopes.yml
summary_line: 4 scopes
tags:
- Image Processing
- Background Removal
- Transparency
- MCP
- Artificial Intelligence
- Image Editing
- OAuth 2.1
token_bound: false
token_urls: []
---
