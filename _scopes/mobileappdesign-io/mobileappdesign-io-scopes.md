---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: mobileappdesign Scopes
name_suffix: OAuth Scopes
note: The MCP protected-resource document advertises scopes_supported [profile, email]. The Clerk authorization server additionally advertises openid, public_metadata, private_metadata and offline_access. No scope reference page is published; descriptions are the standard OIDC meanings and are marked as such.
oauth_evidence: true
overview: 'mobileappdesign publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the mobileappdesign API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: mobileappdesign
provider_slug: mobileappdesign-io
schemes: []
scope_count: 6
scope_names:
- profile
- email
- openid
- offline_access
- public_metadata
- private_metadata
scopes:
- description: Standard OIDC profile claims (advertised by the MCP protected resource).
  flows: []
  scope: profile
- description: Standard OIDC email claims (advertised by the MCP protected resource).
  flows: []
  scope: email
- description: OpenID Connect sign-in (advertised by clerk.mobileappdesign.io only).
  flows: []
  scope: openid
- description: Refresh tokens (advertised by clerk.mobileappdesign.io only).
  flows: []
  scope: offline_access
- description: Advertised by clerk.mobileappdesign.io; not documented by the provider.
  flows: []
  scope: public_metadata
- description: Advertised by clerk.mobileappdesign.io; not documented by the provider.
  flows: []
  scope: private_metadata
slug: mobileappdesign-io-scopes
source_filename: mobileappdesign-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://www.mobileappdesign.io/.well-known/oauth-protected-resource/api/mcp\n- https://www.mobileappdesign.io/.well-known/oauth-authorization-server\nnote: The MCP protected-resource document advertises scopes_supported [profile, email]. The Clerk authorization server additionally advertises openid, public_metadata, private_metadata and offline_access. No scope reference page is published; descriptions are the standard OIDC meanings and are marked as such.\nscopes:\n- name: profile\n  resource: https://www.mobileappdesign.io/api/mcp\n  description: Standard OIDC profile claims (advertised by the MCP protected resource).\n- name: email\n  resource: https://www.mobileappdesign.io/api/mcp\n  description: Standard OIDC email claims (advertised by the MCP protected resource).\n- name: openid\n  resource: authorization-server\n  description: OpenID Connect sign-in (advertised by clerk.mobileappdesign.io only).\n- name: offline_access\n\
  \  resource: authorization-server\n  description: Refresh tokens (advertised by clerk.mobileappdesign.io only).\n- name: public_metadata\n  resource: authorization-server\n  description: Advertised by clerk.mobileappdesign.io; not documented by the provider.\n- name: private_metadata\n  resource: authorization-server\n  description: Advertised by clerk.mobileappdesign.io; not documented by the provider.\n"
source_yaml_url: https://artifacts.apis.io/mobileappdesign-io/scopes/mobileappdesign-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Design
- Mobile App
- iOS
- UI Patterns
- MCP
- Design Inspiration
token_bound: false
token_urls: []
---
