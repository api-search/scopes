---
authorization_urls: []
description: ''
docs: https://aisongmaker.me/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AISongMaker.me Scopes
name_suffix: OAuth Scopes
note: Scopes are the standard OpenID Connect set advertised in the provider's OAuth metadata; the docs publish no product-specific permission scopes. The MCP 401 challenge requests scope="openid profile email".
oauth_evidence: true
overview: 'AISongMaker.me publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AISongMaker.me API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AISongMaker.me
provider_slug: aisongmaker-me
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
- description: Basic profile claims such as name (advertised in scopes_supported).
  flows: []
  scope: profile
- description: Email and email_verified claims (advertised in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens; docs say the token is "refreshed automatically and revocable at any time".
  flows: []
  scope: offline_access
slug: aisongmaker-me-scopes
source_filename: aisongmaker-me-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://aisongmaker.me/.well-known/oauth-protected-resource\n- https://aisongmaker.me/.well-known/oauth-authorization-server\ndocs: https://aisongmaker.me/mcp-server\nnote: Scopes are the standard OpenID Connect set advertised in the provider's OAuth metadata; the docs publish no product-specific permission scopes. The MCP 401 challenge requests scope=\"openid profile email\".\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (advertised in scopes_supported).\n- name: profile\n  description: Basic profile claims such as name (advertised in scopes_supported).\n- name: email\n  description: Email and email_verified claims (advertised in scopes_supported).\n- name: offline_access\n  description: Refresh tokens; docs say the token is \"refreshed automatically and revocable at any time\".\n"
source_yaml_url: https://artifacts.apis.io/aisongmaker-me/scopes/aisongmaker-me-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Music
- Generative AI
- Songwriting
- Lyrics
- MCP
- Audio
token_bound: false
token_urls: []
---
