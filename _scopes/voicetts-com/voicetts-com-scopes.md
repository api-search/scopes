---
authorization_urls: []
description: ''
docs: https://voicetts.com/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: VoiceTTS.com Scopes
name_suffix: OAuth Scopes
note: scopes_supported as served by the protected-resource and authorization-server metadata; the MCP 401 challenge requests scope="openid profile email". The provider documents no fine-grained permission scopes.
oauth_evidence: true
overview: 'VoiceTTS.com publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the VoiceTTS.com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VoiceTTS.com
provider_slug: voicetts-com
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims (name)
  flows: []
  scope: profile
- description: Email address and email_verified claims
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: voicetts-com-scopes
source_filename: voicetts-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source:

  - https://voicetts.com/.well-known/oauth-protected-resource

  - https://voicetts.com/.well-known/oauth-authorization-server

  docs: https://voicetts.com/mcp-server

  note: scopes_supported as served by the protected-resource and authorization-server metadata; the MCP 401 challenge requests scope="openid profile email". The provider documents no fine-grained permission scopes.

  scopes:

  - {name: openid, description: OpenID Connect sign-in}

  - {name: profile, description: Basic profile claims (name)}

  - {name: email, description: Email address and email_verified claims}

  - {name: offline_access, description: Refresh tokens}

  '
source_yaml_url: https://artifacts.apis.io/voicetts-com/scopes/voicetts-com-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Text-to-Speech
- Voice
- Artificial Intelligence
- MCP
- Audio
- Speech Synthesis
token_bound: false
token_urls: []
---
