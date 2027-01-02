---
authorization_urls: []
description: ''
docs: https://getmini.games/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: getmini.games Scopes
name_suffix: OAuth Scopes
note: scopes_supported as served in the RFC 9728 and RFC 8414 metadata; the provider publishes no finer-grained per-tool scopes.
oauth_evidence: true
overview: 'getmini.games publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the getmini.games API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: getmini.games
provider_slug: getmini-games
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
- description: Basic profile claims such as name (standard OIDC scope).
  flows: []
  scope: profile
- description: Email address and email_verified claims (standard OIDC scope).
  flows: []
  scope: email
- description: Refresh tokens; the docs say the token "refreshes by itself and can be revoked at any moment".
  flows: []
  scope: offline_access
slug: getmini-games-scopes
source_filename: getmini-games-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://getmini.games/.well-known/oauth-protected-resource\n- https://getmini.games/.well-known/oauth-authorization-server\ndocs: https://getmini.games/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (standard OIDC scope).\n- name: profile\n  description: Basic profile claims such as name (standard OIDC scope).\n- name: email\n  description: Email address and email_verified claims (standard OIDC scope).\n- name: offline_access\n  description: Refresh tokens; the docs say the token \"refreshes by itself and can be revoked at any moment\".\nnote: scopes_supported as served in the RFC 9728 and RFC 8414 metadata; the provider publishes no finer-grained\n  per-tool scopes.\n"
source_yaml_url: https://artifacts.apis.io/getmini-games/scopes/getmini-games-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Games
- Generative AI
- AI Game Maker
- HTML5
- MCP
- No-Code
token_bound: false
token_urls: []
---
