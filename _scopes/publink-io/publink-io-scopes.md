---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Publink Scopes
name_suffix: OAuth Scopes
note: Only the standard OIDC scopes are advertised in the protected-resource metadata (HTTP 200). Publink publishes no scopes or permissions reference page; product-level permissions (approvals, budget caps) are described in prose only.
oauth_evidence: true
overview: 'Publink publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Publink API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Publink
provider_slug: publink-io
schemes: []
scope_count: 3
scope_names:
- openid
- profile
- email
scopes:
- description: OpenID Connect identity scope (listed in scopes_supported; no Publink description published)
  flows: []
  scope: openid
- description: OpenID Connect profile claims (listed in scopes_supported; no Publink description published)
  flows: []
  scope: profile
- description: OpenID Connect email claim (listed in scopes_supported; no Publink description published)
  flows: []
  scope: email
slug: publink-io-scopes
source_filename: publink-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.publink.io/.well-known/oauth-protected-resource\nname: Publink OAuth scopes\nauthorization_server: https://adf-adserver.us.auth0.com\nscopes:\n- name: openid\n  description: OpenID Connect identity scope (listed in scopes_supported; no Publink description published)\n- name: profile\n  description: OpenID Connect profile claims (listed in scopes_supported; no Publink description published)\n- name: email\n  description: OpenID Connect email claim (listed in scopes_supported; no Publink description published)\nnote: Only the standard OIDC scopes are advertised in the protected-resource metadata (HTTP 200). Publink publishes no scopes or permissions reference page; product-level permissions (approvals, budget caps) are described in prose only.\n"
source_yaml_url: https://artifacts.apis.io/publink-io/scopes/publink-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Advertising
- Ad Tech
- AI Agents
- AdCP
- MCP
- Media Buying
- Programmatic Advertising
- CTV
token_bound: false
token_urls: []
---
