---
authorization_urls: []
description: ''
docs: https://producera.im/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: producera.im Scopes
name_suffix: OAuth Scopes
note: Only OpenID Connect standard scopes are advertised; there are no product-level permission scopes. The docs say the issued token is audience-bound to https://producera.im/mcp alone. API keys carry no scopes.
oauth_evidence: true
overview: 'producera.im publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the producera.im API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: producera.im
provider_slug: producera-im
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (standard scope, advertised in scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims (standard OIDC scope; claims_supported includes name).
  flows: []
  scope: profile
- description: Email claims (standard OIDC scope; claims_supported includes email, email_verified).
  flows: []
  scope: email
- description: Refresh token, so the token "renews in the background" as the MCP page puts it.
  flows: []
  scope: offline_access
slug: producera-im-scopes
source_filename: producera-im-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://producera.im/.well-known/oauth-protected-resource\n- https://producera.im/.well-known/oauth-authorization-server\ndocs: https://producera.im/mcp-server\nnote: Only OpenID Connect standard scopes are advertised; there are no product-level permission scopes. The docs say the issued token is audience-bound to https://producera.im/mcp alone. API keys carry no scopes.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (standard scope, advertised in scopes_supported).\n- name: profile\n  description: Basic profile claims (standard OIDC scope; claims_supported includes name).\n- name: email\n  description: Email claims (standard OIDC scope; claims_supported includes email, email_verified).\n- name: offline_access\n  description: Refresh token, so the token \"renews in the background\" as the MCP page puts it.\n"
source_yaml_url: https://artifacts.apis.io/producera-im/scopes/producera-im-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Music
- AI Music Generation
- Audio
- Instrumentals
- Beat Making
- MCP
- REST API
token_bound: false
token_urls: []
---
