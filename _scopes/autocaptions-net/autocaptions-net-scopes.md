---
api_specs:
- filename: autocaptions-net-openapi-generated.yml
  format: yaml
  label: Auto Captions API
  slug: autocaptions-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autocaptions-net/openapi/_ae-authored/autocaptions-net-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://autocaptions.net/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Auto Captions Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Auto Captions publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Auto Captions API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Auto Captions
provider_slug: autocaptions-net
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: Issue an OpenID Connect ID token for the signed-in Auto Captions user. Required for OIDC-style sign-in.
  flows: []
  scope: openid
- description: Profile claims on the ID token (display name). The provider's OIDC metadata lists `name` as a claim it will return.
  flows: []
  scope: profile
- description: Email identity on the ID token. The provider's OIDC metadata lists `email` and `email_verified` as claims.
  flows: []
  scope: email
- description: Return a refresh_token so the MCP client can refresh the access token without a new browser sign-in.
  flows: []
  scope: offline_access
slug: autocaptions-net-scopes
source_filename: autocaptions-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://autocaptions.net/.well-known/oauth-authorization-server\n- https://autocaptions.net/.well-known/oauth-protected-resource\n- https://autocaptions.net/mcp-server\ndocs: https://autocaptions.net/mcp-server\nsummary:\n  scheme: oauth2\n  flow: authorization_code (PKCE S256)\n  token_audience: https://autocaptions.net/mcp\nscopes:\n- name: openid\n  description: >-\n    Issue an OpenID Connect ID token for the signed-in Auto Captions user. Required for\n    OIDC-style sign-in.\n- name: profile\n  description: >-\n    Profile claims on the ID token (display name). The provider's OIDC metadata lists\n    `name` as a claim it will return.\n- name: email\n  description: >-\n    Email identity on the ID token. The provider's OIDC metadata lists `email` and\n    `email_verified` as claims.\n- name: offline_access\n  description: >-\n    Return a refresh_token so the MCP client can refresh the access token without a new\n  \
  \  browser sign-in.\nnotes:\n- >-\n  Auto Captions does not publish a human-readable scopes reference beyond the OIDC\n  metadata document; the four scopes above are what the server advertises in\n  `scopes_supported`.\n- >-\n  The MCP page says the issued token is limited to `https://autocaptions.net/mcp` only;\n  authorization is coarse (consent-screen \"Allow access\"), and tool-level authorization\n  is not exposed as additional OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/autocaptions-net/scopes/autocaptions-net-scopes.yml
summary_line: 4 scopes
tags:
- Video
- Captions
- Subtitles
- Transcription
- Speech-to-Text
- SRT
- Video Editing
- MCP
token_bound: false
token_urls: []
---
