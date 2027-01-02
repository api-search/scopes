---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Agentmonkey Scopes
name_suffix: OAuth Scopes
note: scopes_supported from the MCP protected-resource metadata. The authorization server additionally lists phone and offline_access.
oauth_evidence: true
overview: 'Agentmonkey publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Agentmonkey API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Agentmonkey
provider_slug: agentmonkey-io
schemes: []
scope_count: 3
scope_names:
- openid
- email
- profile
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Account email address
  flows: []
  scope: email
- description: Account name and picture
  flows: []
  scope: profile
slug: agentmonkey-io-scopes
source_filename: agentmonkey-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://agentmonkey.io/.well-known/oauth-protected-resource\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: email\n  description: Account email address\n- name: profile\n  description: Account name and picture\nnote: scopes_supported from the MCP protected-resource metadata. The authorization server additionally lists phone and offline_access.\n"
source_yaml_url: https://artifacts.apis.io/agentmonkey-io/scopes/agentmonkey-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- MCP
- Browser Extension
- Userscripts
- Artificial Intelligence
- Web Customization
token_bound: false
token_urls: []
---
