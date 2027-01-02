---
authorization_urls: []
description: ''
docs: https://customsong.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CustomSong.io Scopes
name_suffix: OAuth Scopes
note: The authorization server advertises only OpenID Connect identity scopes; there are no resource-specific scopes, so a granted token carries the user's full MCP access. The MCP 401 challenge requests scope "openid profile email".
oauth_evidence: true
overview: 'CustomSong.io publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CustomSong.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CustomSong.io
provider_slug: customsong-io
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
- description: Email and email_verified claims (advertised in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: customsong-io-scopes
source_filename: customsong-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: CustomSong.io OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://customsong.io/.well-known/oauth-protected-resource\n- https://customsong.io/.well-known/oauth-authorization-server\ndocs: https://customsong.io/mcp-server\nnote: The authorization server advertises only OpenID Connect identity scopes; there are no resource-specific scopes, so a granted token carries the user's full MCP access. The MCP 401 challenge requests scope \"openid profile email\".\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (advertised in scopes_supported).\n- name: profile\n  description: Basic profile claims (advertised in scopes_supported).\n- name: email\n  description: Email and email_verified claims (advertised in scopes_supported).\n- name: offline_access\n  description: Refresh tokens (grant_types_supported includes refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/customsong-io/scopes/customsong-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Music
- Generative AI
- Songs
- Gifts
- MCP
- OAuth
token_bound: false
token_urls: []
---
