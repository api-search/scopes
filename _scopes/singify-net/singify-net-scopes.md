---
authorization_urls: []
description: ''
docs: https://singify.net/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Toplinery Scopes
name_suffix: OAuth Scopes
note: Scopes are standard OIDC scopes published in the protected-resource and authorization-server metadata; no product-specific permission scopes are documented.
oauth_evidence: true
overview: 'Toplinery publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Toplinery API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Toplinery
provider_slug: singify-net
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
- description: Basic profile claims such as name (listed in scopes_supported).
  flows: []
  scope: profile
- description: Email and email_verified claims (listed in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens; the docs say the client token "refreshes by itself".
  flows: []
  scope: offline_access
slug: singify-net-scopes
source_filename: singify-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://singify.net/.well-known/oauth-protected-resource\ndocs: https://singify.net/mcp-server\nname: Toplinery OAuth scopes\nresource: https://singify.net/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (listed in scopes_supported).\n- name: profile\n  description: Basic profile claims such as name (listed in scopes_supported).\n- name: email\n  description: Email and email_verified claims (listed in scopes_supported).\n- name: offline_access\n  description: Refresh tokens; the docs say the client token \"refreshes by itself\".\nchallenge_scope: openid profile email\nnote: Scopes are standard OIDC scopes published in the protected-resource and authorization-server metadata; no product-specific permission scopes are documented.\n"
source_yaml_url: https://artifacts.apis.io/singify-net/scopes/singify-net-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Music
- Audio
- Artificial Intelligence
- Voice
- MCP
- Songwriting
token_bound: false
token_urls: []
---
