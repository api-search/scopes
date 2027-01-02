---
authorization_urls: []
description: ''
docs: https://sonato.net/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Sonato.net Scopes
name_suffix: OAuth Scopes
note: Only OIDC identity scopes are advertised; there are no per-tool permission scopes.
oauth_evidence: true
overview: 'Sonato.net publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sonato.net API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sonato.net
provider_slug: sonato-net
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: sonato-net-scopes
source_filename: sonato-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://sonato.net/.well-known/oauth-protected-resource\ndocs: https://sonato.net/mcp-server\nname: Sonato.net OAuth scopes\nscopes:\n- name: openid\n  source: scopes_supported in protected-resource and authorization-server metadata\n- name: profile\n  source: scopes_supported in protected-resource and authorization-server metadata\n- name: email\n  source: scopes_supported in protected-resource and authorization-server metadata\n- name: offline_access\n  source: scopes_supported in protected-resource and authorization-server metadata\nnote: Only OIDC identity scopes are advertised; there are no per-tool permission scopes.\n"
source_yaml_url: https://artifacts.apis.io/sonato-net/scopes/sonato-net-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Music
- Sheet Music
- Music Notation
- Generative AI
- MCP
- OAuth
token_bound: false
token_urls: []
---
