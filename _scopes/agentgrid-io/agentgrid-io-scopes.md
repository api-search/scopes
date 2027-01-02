---
api_specs:
- filename: agentgrid-io-openapi-generated.yml
  format: yaml
  label: AgentGrid Agent HTTP API
  slug: agentgrid-agent-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgrid-io/openapi/_ae-authored/agentgrid-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://agentgrid.io/docs/governance/what-your-agent-can-do
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AgentGrid.io Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AgentGrid.io publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the AgentGrid.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AgentGrid.io
provider_slug: agentgrid-io
schemes: []
scope_count: 1
scope_names:
- mcp:tools
scopes:
- description: Access to the AgentGrid MCP tools; effective permissions are further limited by the workspace grants and capabilities (read, write, share, publish) the human approved, checked on every call.
  flows: []
  scope: mcp:tools
slug: agentgrid-io-scopes
source_filename: agentgrid-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: AgentGrid.io OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://api.agentgrid.io/.well-known/oauth-authorization-server\ndocs: https://agentgrid.io/docs/governance/what-your-agent-can-do\nscopes:\n- name: mcp:tools\n  description: Access to the AgentGrid MCP tools; effective permissions are further limited by the workspace grants and capabilities (read, write, share, publish) the human approved, checked on every call.\n"
source_yaml_url: https://artifacts.apis.io/agentgrid-io/scopes/agentgrid-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Agents
- MCP
- Collaboration
- Workspace
- Artifacts
- Publishing
- Developer Tools
token_bound: false
token_urls: []
---
