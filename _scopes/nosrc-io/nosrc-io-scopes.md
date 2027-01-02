---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: nosrc.io Scopes
name_suffix: OAuth Scopes
note: Scope names only; the provider publishes no per-scope descriptions.
oauth_evidence: true
overview: 'nosrc.io publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the nosrc.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: nosrc.io
provider_slug: nosrc-io
schemes: []
scope_count: 4
scope_names:
- mcp:read
- mcp:write
- mcp:admin
- offline_access
scopes:
- description: Advertised in the authorization server metadata and the MCP protected-resource metadata; the WWW-Authenticate challenge on https://mcp.nosrc.io names it.
  flows: []
  scope: mcp:read
- description: Advertised in the authorization server scopes_supported.
  flows: []
  scope: mcp:write
- description: Advertised in the authorization server scopes_supported.
  flows: []
  scope: mcp:admin
- description: Advertised in the authorization server scopes_supported (refresh tokens).
  flows: []
  scope: offline_access
slug: nosrc-io-scopes
source_filename: nosrc-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.nosrc.io/.well-known/oauth-authorization-server\nscopes:\n- name: mcp:read\n  description: Advertised in the authorization server metadata and the MCP protected-resource metadata; the WWW-Authenticate\n    challenge on https://mcp.nosrc.io names it.\n- name: mcp:write\n  description: Advertised in the authorization server scopes_supported.\n- name: mcp:admin\n  description: Advertised in the authorization server scopes_supported.\n- name: offline_access\n  description: Advertised in the authorization server scopes_supported (refresh tokens).\nnote: Scope names only; the provider publishes no per-scope descriptions.\n"
source_yaml_url: https://artifacts.apis.io/nosrc-io/scopes/nosrc-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- MCP
- AI Agents
- Serverless
- Edge Computing
- Webhook
- Hosting
- Developer Tools
token_bound: false
token_urls: []
---
