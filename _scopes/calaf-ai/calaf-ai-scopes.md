---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Calaf Scopes
name_suffix: OAuth Scopes
note: Scopes are the generic OIDC scopes the authorization server advertises in scopes_supported. Calaf documents no product-specific scopes; access is governed by the user's own account permissions (row-level security), per https://github.com/gallaghern51-art/calaf-mcp.
oauth_evidence: true
overview: 'Calaf publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Calaf API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Calaf
provider_slug: calaf-ai
schemes: []
scope_count: 5
scope_names:
- openid
- profile
- email
- phone
- offline_access
scopes:
- description: OpenID Connect sign-in (advertised in scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims (advertised in scopes_supported).
  flows: []
  scope: profile
- description: Email claims (advertised in scopes_supported).
  flows: []
  scope: email
- description: Phone claims (advertised in scopes_supported).
  flows: []
  scope: phone
- description: Refresh tokens (advertised in scopes_supported; grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: calaf-ai-scopes
source_filename: calaf-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://calaf.ai/.well-known/oauth-authorization-server\nname: Calaf OAuth scopes\nnote: Scopes are the generic OIDC scopes the authorization server advertises in scopes_supported. Calaf documents no\n  product-specific scopes; access is governed by the user's own account permissions (row-level security), per\n  https://github.com/gallaghern51-art/calaf-mcp.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (advertised in scopes_supported).\n- name: profile\n  description: Basic profile claims (advertised in scopes_supported).\n- name: email\n  description: Email claims (advertised in scopes_supported).\n- name: phone\n  description: Phone claims (advertised in scopes_supported).\n- name: offline_access\n  description: Refresh tokens (advertised in scopes_supported; grant_types_supported includes refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/calaf-ai/scopes/calaf-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- MBA Recruiting
- Career Management
- Recruiting
- Education
- Artificial Intelligence
- MCP
- Networking
token_bound: false
token_urls: []
---
