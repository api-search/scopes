---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: WeWeb Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'WeWeb publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the WeWeb API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: WeWeb
provider_slug: wewebio
schemes: []
scope_count: 1
scope_names:
- mcp:write
scopes:
- description: Access to the WeWeb MCP server on behalf of the signed-in user (the only scope advertised in scopes_supported by both the protected-resource and authorization-server metadata).
  flows: []
  scope: mcp:write
slug: wewebio-scopes
source_filename: wewebio-scopes.yml
source_heading: OAuth Scopes
source_url: https://api.weweb.io/.well-known/oauth-authorization-server
source_yaml: "name: WeWeb OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://ai-api.weweb.io/.well-known/oauth-protected-resource/v1/mcp\nsources:\n- https://api.weweb.io/.well-known/oauth-authorization-server\nscopes:\n- name: mcp:write\n  description: Access to the WeWeb MCP server on behalf of the signed-in user (the only scope advertised in scopes_supported\n    by both the protected-resource and authorization-server metadata).\n  surface: https://ai-api.weweb.io/v1/mcp\n"
source_yaml_url: https://artifacts.apis.io/wewebio/scopes/wewebio-scopes.yml
summary_line: 1 scope
tags:
- Company
- No-Code
- Low-Code
- Application Builder
- Internal Tools
- MCP
- AI Agents
- Backend-as-a-Service
token_bound: false
token_urls: []
---
