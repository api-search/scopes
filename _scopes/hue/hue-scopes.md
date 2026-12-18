---
api_specs:
- filename: hue-openapi-generated.yml
  format: yaml
  label: Hue API
  slug: hue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hue/openapi/_ae-authored/hue-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.hue.run/agents/mcp-server.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hue Scopes
name_suffix: OAuth Scopes
note: The docs describe access as Read / Read and write rather than publishing a scope table; the scope strings come from the server's own 401 challenge recorded in apis.yml.
oauth_evidence: true
overview: 'Hue publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hue API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hue
provider_slug: hue
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read project data through the MCP server (Read access inspects data). Advertised in the WWW-Authenticate scope of the MCP server's 401 (recorded in apis.yml).
  flows: []
  scope: mcp:read
- description: Change project data through MCP tools (Read and write access); writes are also hidden by ?read_only=true.
  flows: []
  scope: mcp:write
slug: hue-scopes
source_filename: hue-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.hue.run/agents/mcp-server.md\ndocs: https://docs.hue.run/agents/mcp-server.md\napplies_to: Hue MCP server (https://mcp.hue.run/mcp) OAuth sign-in\nscopes:\n- name: mcp:read\n  description: Read project data through the MCP server (Read access inspects data). Advertised in the WWW-Authenticate scope of the MCP server's 401 (recorded in apis.yml).\n- name: mcp:write\n  description: Change project data through MCP tools (Read and write access); writes are also hidden by ?read_only=true.\nnote: The docs describe access as Read / Read and write rather than publishing a scope table; the scope strings come from the server's own 401 challenge recorded in apis.yml.\n"
source_yaml_url: https://artifacts.apis.io/hue/scopes/hue-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Agents
- Simulation
- Evaluations
- Testing
- Observability
- MCP
token_bound: false
token_urls: []
---
