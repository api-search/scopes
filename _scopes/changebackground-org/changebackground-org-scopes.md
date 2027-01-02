---
authorization_urls: []
description: ''
docs: https://changebackground.org/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ChangeBackground.org Scopes
name_suffix: OAuth Scopes
note: Scopes are those advertised in scopes_supported by the protected-resource and authorization-server metadata; the MCP server's 401 challenge requests "openid profile email". No product-level permission scopes are published.
oauth_evidence: true
overview: 'ChangeBackground.org publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ChangeBackground.org API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ChangeBackground.org
provider_slug: changebackground-org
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
- description: Email address claims (email, email_verified).
  flows: []
  scope: email
- description: Refresh token so the assistant can refresh its own token.
  flows: []
  scope: offline_access
slug: changebackground-org-scopes
source_filename: changebackground-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: ChangeBackground.org OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://changebackground.org/.well-known/oauth-protected-resource\ndocs: https://changebackground.org/mcp-server\nnote: Scopes are those advertised in scopes_supported by the protected-resource and authorization-server metadata; the MCP server's 401 challenge requests \"openid profile email\". No product-level permission scopes are published.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email address claims (email, email_verified).\n- name: offline_access\n  description: Refresh token so the assistant can refresh its own token.\n"
source_yaml_url: https://artifacts.apis.io/changebackground-org/scopes/changebackground-org-scopes.yml
summary_line: 4 scopes
tags:
- Artificial Intelligence
- Image Editing
- Background Removal
- Photo Editing
- Generative AI
- MCP
- Product Photography
token_bound: false
token_urls: []
---
