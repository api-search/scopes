---
authorization_urls: []
description: ''
docs: https://docs.redbird.io/docs/activating-redbird-in-claude
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Redbird Scopes
name_suffix: OAuth Scopes
note: The REST API uses a non-OAuth token; OAuth applies only to the MCP server.
oauth_evidence: true
overview: 'Redbird publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Redbird API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Redbird
provider_slug: redbird
schemes: []
scope_count: 1
scope_names:
- redbird:mcp
scopes:
- description: Access to the Redbird MCP server (the only scope advertised in scopes_supported)
  flows: []
  scope: redbird:mcp
slug: redbird-scopes
source_filename: redbird-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://mcp.redbird.io/.well-known/oauth-protected-resource\n- https://mcp.redbird.io/.well-known/oauth-authorization-server\ndocs: https://docs.redbird.io/docs/activating-redbird-in-claude\nscopes:\n- name: redbird:mcp\n  description: Access to the Redbird MCP server (the only scope advertised in scopes_supported)\n  api: Redbird MCP Server\nnote: The REST API uses a non-OAuth token; OAuth applies only to the MCP server.\n"
source_yaml_url: https://artifacts.apis.io/redbird/scopes/redbird-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- Workflow Automation
- Analytics
- Data Integration
- Reporting
- MCP
- AI Agents
token_bound: false
token_urls: []
---
