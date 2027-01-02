---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Vobi Scopes
name_suffix: OAuth Scopes
note: Vobi publishes no scope reference page; per the MCP feature page the connector acts with the signed-in user's own module permissions.
oauth_evidence: true
overview: 'Vobi publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Vobi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vobi
provider_slug: vobi
schemes: []
scope_count: 2
scope_names:
- mcp
- openid
scopes:
- description: Scope advertised by the protected resource https://api.vobi.com.br/mcp (scopes_supported in its resource metadata).
  flows: []
  scope: mcp
- description: OpenID Connect scope advertised by the authorization server https://api.vobi.com.br/v2/oauth.
  flows: []
  scope: openid
slug: vobi-scopes
source_filename: vobi-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://api.vobi.com.br/.well-known/oauth-protected-resource/mcp\n- https://api.vobi.com.br/.well-known/oauth-authorization-server\napplies_to: Vobi MCP Server (https://api.vobi.com.br/mcp)\nscopes:\n- name: mcp\n  description: Scope advertised by the protected resource https://api.vobi.com.br/mcp (scopes_supported in its resource metadata).\n- name: openid\n  description: OpenID Connect scope advertised by the authorization server https://api.vobi.com.br/v2/oauth.\nnote: Vobi publishes no scope reference page; per the MCP feature page the connector acts with the signed-in user's own module permissions.\n"
source_yaml_url: https://artifacts.apis.io/vobi/scopes/vobi-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Construction
- Project Management
- Architecture
- Brazil
- MCP
- AI Agents
- Payments
token_bound: false
token_urls: []
---
