---
authorization_urls: []
description: ''
docs: https://www.skala.io/blog/skala-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Skala Scopes
name_suffix: OAuth Scopes
note: scopes_supported in both the protected-resource metadata and the authorization-server metadata (https://ai.skala.io/.well-known/oauth-authorization-server) lists only "openid". The docs publish no scope or permissions reference.
oauth_evidence: true
overview: 'Skala publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Skala API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Skala
provider_slug: skala-io
schemes: []
scope_count: 1
scope_names:
- openid
scopes:
- description: OpenID Connect scope; the only scope advertised by the Skala MCP authorization server.
  flows: []
  scope: openid
slug: skala-io-scopes
source_filename: skala-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: https://ai.skala.io/.well-known/oauth-protected-resource\ndocs: https://www.skala.io/blog/skala-mcp\nname: Skala OAuth scopes\nnote: scopes_supported in both the protected-resource metadata and the authorization-server metadata (https://ai.skala.io/.well-known/oauth-authorization-server) lists only \"openid\". The docs publish no scope or permissions reference.\nscopes:\n- name: openid\n  description: OpenID Connect scope; the only scope advertised by the Skala MCP authorization server.\n"
source_yaml_url: https://artifacts.apis.io/skala-io/scopes/skala-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Legal
- Incorporation
- Startups
- Legal Documents
- Trademarks
- Fundraising
- MCP
- AI Agents
token_bound: false
token_urls: []
---
