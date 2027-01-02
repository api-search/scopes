---
authorization_urls: []
description: ''
docs: https://livestreampusher.com/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: LiveStreamPusher.com Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LiveStreamPusher.com publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LiveStreamPusher.com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LiveStreamPusher.com
provider_slug: livestreampusher-com
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: Issue an OpenID Connect id token identifying the signed-in LiveStreamPusher.com user to the MCP client.
  flows: []
  scope: openid
- description: Return the user's basic profile claims (name) on the id token.
  flows: []
  scope: profile
- description: Return the user's email address and email_verified claim on the id token.
  flows: []
  scope: email
- description: Issue a refresh token so the MCP client can keep the session open and run jobs without re-prompting the user.
  flows: []
  scope: offline_access
slug: livestreampusher-com-scopes
source_filename: livestreampusher-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://livestreampusher.com/.well-known/oauth-authorization-server\ndocs: https://livestreampusher.com/mcp-server\nscopes:\n- name: openid\n  description: Issue an OpenID Connect id token identifying the signed-in LiveStreamPusher.com\n    user to the MCP client.\n- name: profile\n  description: Return the user's basic profile claims (name) on the id token.\n- name: email\n  description: Return the user's email address and email_verified claim on the id\n    token.\n- name: offline_access\n  description: Issue a refresh token so the MCP client can keep the session open and\n    run jobs without re-prompting the user.\nnotes: Scopes read verbatim from the OAuth authorization-server metadata (`scopes_supported`)\n  and the OAuth-protected-resource metadata. These are the standard OIDC core and\n  offline-access scopes; no product-specific scopes are declared, so the token grants\n  the signed-in user's full MCP surface and jobs\
  \ spend their own credits.\n"
source_yaml_url: https://artifacts.apis.io/livestreampusher-com/scopes/livestreampusher-com-scopes.yml
summary_line: 4 scopes
tags:
- Live Streaming
- OBS
- Multistream
- RTMP
- Simulcasting
- AI Captions
- Video
- Clips
- VOD
- MCP
token_bound: false
token_urls: []
---
