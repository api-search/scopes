---
authorization_urls: []
description: ''
docs: https://image-translator.org/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Image Translator Scopes
name_suffix: OAuth Scopes
note: Only OpenID Connect identity scopes are published; the docs say the client receives a token scoped to the resource https://image-translator.org/mcp rather than to per-tool permissions.
oauth_evidence: true
overview: 'Image Translator publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Image Translator API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Image Translator
provider_slug: image-translator-org
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile claims (name).
  flows: []
  scope: profile
- description: Email address and email_verified claims.
  flows: []
  scope: email
- description: Refresh tokens; the docs state the token refreshes on its own and can be revoked from Settings.
  flows: []
  scope: offline_access
slug: image-translator-org-scopes
source_filename: image-translator-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://image-translator.org/.well-known/oauth-protected-resource\n- https://image-translator.org/.well-known/oauth-authorization-server\ndocs: https://image-translator.org/mcp-server\nnote: Only OpenID Connect identity scopes are published; the docs say the client receives a token scoped to the resource https://image-translator.org/mcp rather than to per-tool permissions.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email address and email_verified claims.\n- name: offline_access\n  description: Refresh tokens; the docs state the token refreshes on its own and can be revoked from Settings.\n"
source_yaml_url: https://artifacts.apis.io/image-translator-org/scopes/image-translator-org-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Translation
- Image Translation
- OCR
- Travel
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
