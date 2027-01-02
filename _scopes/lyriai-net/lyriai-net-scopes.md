---
authorization_urls: []
description: ''
docs: https://lyriai.net/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Lyriai.net Scopes
name_suffix: OAuth Scopes
note: The provider publishes only identity scopes; no per-tool or resource scopes are documented. The token is audience-bound to https://lyriai.net/mcp.
oauth_evidence: true
overview: 'Lyriai.net publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Lyriai.net API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Lyriai.net
provider_slug: lyriai-net
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (scopes_supported in the published metadata).
  flows: []
  scope: openid
- description: Basic profile claims (name).
  flows: []
  scope: profile
- description: Email and email_verified claims.
  flows: []
  scope: email
- description: Refresh tokens, so the assistant "refreshes itself" per the MCP server docs.
  flows: []
  scope: offline_access
slug: lyriai-net-scopes
source_filename: lyriai-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://lyriai.net/.well-known/oauth-protected-resource\n- https://lyriai.net/.well-known/oauth-authorization-server\ndocs: https://lyriai.net/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in the published metadata).\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email and email_verified claims.\n- name: offline_access\n  description: Refresh tokens, so the assistant \"refreshes itself\" per the MCP server docs.\nnote: The provider publishes only identity scopes; no per-tool or resource scopes are documented. The token is audience-bound to https://lyriai.net/mcp.\n"
source_yaml_url: https://artifacts.apis.io/lyriai-net/scopes/lyriai-net-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Music
- Music Generation
- Generative AI
- Audio
- MCP
- Background Music
token_bound: false
token_urls: []
---
