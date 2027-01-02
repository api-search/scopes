---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Terrakotta Scopes
name_suffix: OAuth Scopes
note: The protected-resource metadata for https://api.terrakotta.ai/mcp lists scopes_supported as an empty array; the two scopes come from the authorization server metadata.
oauth_evidence: true
overview: 'Terrakotta publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Terrakotta API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Terrakotta
provider_slug: terrakotta
schemes: []
scope_count: 2
scope_names:
- mcp:tools
- mcp:read
scopes:
- description: Listed in scopes_supported of the authorization-server metadata (MCP tool access); the provider publishes no scope descriptions.
  flows: []
  scope: mcp:tools
- description: Listed in scopes_supported of the authorization-server metadata (MCP read access); the provider publishes no scope descriptions.
  flows: []
  scope: mcp:read
slug: terrakotta-scopes
source_filename: terrakotta-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.terrakotta.ai/.well-known/oauth-authorization-server\ndocs: null\nscopes:\n- name: mcp:tools\n  description: Listed in scopes_supported of the authorization-server metadata (MCP tool access); the provider publishes no scope descriptions.\n- name: mcp:read\n  description: Listed in scopes_supported of the authorization-server metadata (MCP read access); the provider publishes no scope descriptions.\nnote: The protected-resource metadata for https://api.terrakotta.ai/mcp lists scopes_supported as an empty array; the two scopes come from the authorization server metadata.\n"
source_yaml_url: https://artifacts.apis.io/terrakotta/scopes/terrakotta-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Commercial Real Estate
- Prospecting
- Skip Tracing
- Power Dialer
- Artificial Intelligence
- MCP
- Sales
token_bound: false
token_urls: []
---
