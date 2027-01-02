---
authorization_urls: []
description: ''
docs: https://makemusicai.net/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: MakeMusicAI.net Scopes
name_suffix: OAuth Scopes
note: The 401 challenge from /mcp requests scope="openid profile email".
oauth_evidence: true
overview: 'MakeMusicAI.net publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MakeMusicAI.net API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MakeMusicAI.net
provider_slug: makemusicai-net
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (scopes_supported in the protected-resource and authorization-server metadata).
  flows: []
  scope: openid
- description: Profile claims (name).
  flows: []
  scope: profile
- description: Email claims (email, email_verified).
  flows: []
  scope: email
- description: Refresh tokens; the docs say the token "refreshes by itself and you can revoke it from Settings".
  flows: []
  scope: offline_access
slug: makemusicai-net-scopes
source_filename: makemusicai-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://makemusicai.net/.well-known/oauth-protected-resource\n- https://makemusicai.net/.well-known/oauth-authorization-server\ndocs: https://makemusicai.net/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in the protected-resource and authorization-server metadata).\n- name: profile\n  description: Profile claims (name).\n- name: email\n  description: Email claims (email, email_verified).\n- name: offline_access\n  description: Refresh tokens; the docs say the token \"refreshes by itself and you can revoke it from Settings\".\nnote: The 401 challenge from /mcp requests scope=\"openid profile email\".\n"
source_yaml_url: https://artifacts.apis.io/makemusicai-net/scopes/makemusicai-net-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Music
- Audio Generation
- Game Development
- MCP
token_bound: false
token_urls: []
---
