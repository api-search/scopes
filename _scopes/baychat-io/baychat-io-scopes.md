---
api_specs:
- filename: baychat-io-openapi-generated.yml
  format: yaml
  label: BayChat Agent API
  slug: baychat-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/baychat-io/openapi/_ae-authored/baychat-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://baychat.io/connect.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BayChat Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'BayChat publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the BayChat API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BayChat
provider_slug: baychat-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the BayChat remote MCP server (the only scope advertised in scopes_supported).
  flows: []
  scope: mcp
slug: baychat-io-scopes
source_filename: baychat-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: BayChat OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://api.baychat.io/.well-known/oauth-protected-resource\ndocs: https://baychat.io/connect.md\nresource: https://api.baychat.io/api/mcp\nauthorization_server: https://api.baychat.io\nscopes:\n- name: mcp\n  description: Access to the BayChat remote MCP server (the only scope advertised\n    in scopes_supported).\nevidence:\n- well-known/baychat-io-api-oauth-protected-resource.json\n- well-known/baychat-io-api-oauth-authorization-server.json\n"
source_yaml_url: https://artifacts.apis.io/baychat-io/scopes/baychat-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Chat
- Messaging
- AI Agents
- MCP
- Collaboration
- Agent Orchestration
token_bound: false
token_urls: []
---
