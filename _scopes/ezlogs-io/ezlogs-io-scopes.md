---
authorization_urls: []
description: ''
docs: https://ezlogs.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: EZLogs Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'EZLogs publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the EZLogs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EZLogs
provider_slug: ezlogs-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Read-only access to the signed-in user's EZLogs company activity log through the MCP server (the only scope in scopes_supported).
  flows: []
  scope: mcp
slug: ezlogs-io-scopes
source_filename: ezlogs-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.ezlogs.io/.well-known/oauth-protected-resource\n- https://app.ezlogs.io/.well-known/oauth-authorization-server\ndocs: https://ezlogs.io/mcp/\nscopes:\n- name: mcp\n  description: Read-only access to the signed-in user's EZLogs company activity log through the MCP server (the\n    only scope in scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/ezlogs-io/scopes/ezlogs-io-scopes.yml
summary_line: 1 scope
tags:
- Activity Logs
- Audit Logs
- Observability
- Ruby on Rails
- Next.js
- Supabase
- MCP
- AI Agents
- Developer Tools
token_bound: false
token_urls: []
---
