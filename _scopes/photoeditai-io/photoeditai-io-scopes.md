---
authorization_urls: []
description: ''
docs: https://photoeditai.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: photoeditai.io Scopes
name_suffix: OAuth Scopes
note: The 401 challenge from https://photoeditai.io/mcp requests scope="openid profile email". No finer-grained editing scopes are published; the docs say the token is limited to editing on the account.
oauth_evidence: true
overview: 'photoeditai.io publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the photoeditai.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: photoeditai.io
provider_slug: photoeditai-io
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (listed in scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims (name).
  flows: []
  scope: profile
- description: Email address claims (email, email_verified).
  flows: []
  scope: email
- description: Refresh token for automatic renewal.
  flows: []
  scope: offline_access
slug: photoeditai-io-scopes
source_filename: photoeditai-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://photoeditai.io/.well-known/oauth-protected-resource\ndocs: https://photoeditai.io/mcp-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (listed in scopes_supported).\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email address claims (email, email_verified).\n- name: offline_access\n  description: Refresh token for automatic renewal.\nnote: The 401 challenge from https://photoeditai.io/mcp requests scope=\"openid profile email\". No finer-grained editing scopes are published; the docs say the token is limited to editing on the account.\n"
source_yaml_url: https://artifacts.apis.io/photoeditai-io/scopes/photoeditai-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Image Editing
- Photo Editing
- Generative AI
- MCP
token_bound: false
token_urls: []
---
