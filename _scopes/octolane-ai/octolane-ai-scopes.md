---
api_specs:
- filename: octolane-ai-crm-api-openapi.yml
  format: yaml
  label: Octolane CRM API
  slug: octolane-ai-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octolane-ai/openapi/octolane-ai-crm-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.octolane.com/docs/mcp/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Octolane Scopes
name_suffix: OAuth Scopes
note: These are advertised scope names, not a documented way to create a read-only API key. Treat a connected key as capable of writes within its member's access.
oauth_evidence: true
overview: 'Octolane publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Octolane API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Octolane
provider_slug: octolane-ai
schemes: []
scope_count: 2
scope_names:
- crm:read
- crm:write
scopes:
- description: Read CRM data within the connected member's access
  flows: []
  scope: crm:read
- description: Write CRM data within the connected member's access
  flows: []
  scope: crm:write
slug: octolane-ai-scopes
source_filename: octolane-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://www.octolane.com/docs/mcp/authentication\n- https://mcp.octolane.com/.well-known/oauth-authorization-server\ndocs: https://www.octolane.com/docs/mcp/authentication\napplies_to: Octolane MCP Server (https://mcp.octolane.com/mcp). The REST API uses personal API keys (x-api-key) and declares no OAuth scopes.\nauthorization_server: https://mcp.octolane.com/\nnote: These are advertised scope names, not a documented way to create a read-only API key. Treat a connected key as capable of writes within its member's access.\nscopes:\n- name: crm:read\n  description: Read CRM data within the connected member's access\n- name: crm:write\n  description: Write CRM data within the connected member's access\n"
source_yaml_url: https://artifacts.apis.io/octolane-ai/scopes/octolane-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- Agents
- MCP
- Pipeline Management
- Sales Automation
token_bound: false
token_urls: []
---
