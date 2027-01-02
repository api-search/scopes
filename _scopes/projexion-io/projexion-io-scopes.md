---
authorization_urls: []
description: ''
docs: https://www.projexion.io/mcp-docs/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Projexion Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Projexion publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Projexion API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Projexion
provider_slug: projexion-io
schemes: []
scope_count: 2
scope_names:
- projexion.read
- projexion.write
scopes:
- description: Read access through the MCP server (read-only tools).
  flows: []
  scope: projexion.read
- description: 'Change access. The MCP server instructions say: "A tool error saying it is missing projexion.write means this connection allows reading only"; the docs mark write_graphql as "Needs the change permission".'
  flows: []
  scope: projexion.write
slug: projexion-io-scopes
source_filename: projexion-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.projexion.io/.well-known/oauth-protected-resource\n- https://api.projexion.io/.well-known/oauth-authorization-server\ndocs: https://www.projexion.io/mcp-docs/\nscopes:\n- name: projexion.read\n  description: Read access through the MCP server (read-only tools).\n- name: projexion.write\n  description: 'Change access. The MCP server instructions say: \"A tool error saying it is missing projexion.write means this connection allows reading only\"; the docs mark write_graphql as \"Needs the change permission\".'\n"
source_yaml_url: https://artifacts.apis.io/projexion-io/scopes/projexion-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Construction
- Analytics
- Business Intelligence
- MCP
- Dashboards
- KPIs
- Procore
token_bound: false
token_urls: []
---
