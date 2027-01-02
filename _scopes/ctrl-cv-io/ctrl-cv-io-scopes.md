---
authorization_urls: []
description: ''
docs: https://ctrl-cv.io/privacy/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ctrl-cv Scopes
name_suffix: OAuth Scopes
note: Both scopes are requested together in the MCP 401 challenge; ctrl-cv defines no product-specific permission scopes.
oauth_evidence: true
overview: 'ctrl-cv publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ctrl-cv API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ctrl-cv
provider_slug: ctrl-cv-io
schemes: []
scope_count: 2
scope_names:
- openid
- https://www.googleapis.com/auth/userinfo.email
scopes:
- description: OpenID Connect sign-in (Google account identifier).
  flows: []
  scope: openid
- description: The Google account email address. The privacy policy says ctrl-cv receives only the Google account identifier and email address.
  flows: []
  scope: https://www.googleapis.com/auth/userinfo.email
slug: ctrl-cv-io-scopes
source_filename: ctrl-cv-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.ctrl-cv.io/.well-known/oauth-authorization-server\n- https://app.ctrl-cv.io/.well-known/oauth-protected-resource/mcp\ndocs: https://ctrl-cv.io/privacy/\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (Google account identifier).\n  source: scopes_supported in the authorization-server and protected-resource metadata\n- name: https://www.googleapis.com/auth/userinfo.email\n  description: The Google account email address. The privacy policy says ctrl-cv receives only the Google account identifier and email address.\n  source: scopes_supported in the authorization-server and protected-resource metadata\nnote: Both scopes are requested together in the MCP 401 challenge; ctrl-cv defines no product-specific permission scopes.\n"
source_yaml_url: https://artifacts.apis.io/ctrl-cv-io/scopes/ctrl-cv-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- MCP
- Clipboard
- AI Assistant
- Productivity
- Context Sharing
- OAuth
token_bound: false
token_urls: []
---
