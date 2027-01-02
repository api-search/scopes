---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Toven AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Toven AI publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Toven AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Toven AI
provider_slug: tovenai
schemes: []
scope_count: 1
scope_names:
- mcp:tools
scopes:
- description: Access to the tools exposed by the Toven compliance platform MCP server (https://compliance.toven.ai/mcp). Listed in scopes_supported of both the authorization-server and protected-resource metadata; no further description is published.
  flows: []
  scope: mcp:tools
slug: tovenai-scopes
source_filename: tovenai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://compliance.toven.ai/.well-known/oauth-authorization-server\n- https://compliance.toven.ai/.well-known/oauth-protected-resource/mcp\ndocs: null\nscopes:\n- name: mcp:tools\n  description: Access to the tools exposed by the Toven compliance platform MCP server (https://compliance.toven.ai/mcp). Listed in scopes_supported of both the authorization-server and protected-resource metadata; no further description is published.\n  resource: https://compliance.toven.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/tovenai/scopes/tovenai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Compliance
- RegTech
- Financial Services
- Trade Surveillance
- Artificial Intelligence
- AI Agents
- MCP
token_bound: false
token_urls: []
---
