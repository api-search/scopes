---
authorization_urls: []
description: ''
docs: https://ruam.ai/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ruam AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Ruam AI publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ruam AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ruam AI
provider_slug: ruam-ai
schemes: []
scope_count: 5
scope_names:
- ruam:read
- ruam:write
- agent:runs
- memory:read
- memory:propose
scopes:
- description: Read access for chat assistants (hours, team, time off, approvals).
  flows: []
  scope: ruam:read
- description: Changes the person confirms (time off requests, approvals); Team plan and up per ruam.ai/mcp.
  flows: []
  scope: ruam:write
- description: Coding agents log runs.
  flows: []
  scope: agent:runs
- description: Advertised in protected-resource metadata; not described in docs.
  flows: []
  scope: memory:read
- description: Advertised in protected-resource metadata; not described in docs.
  flows: []
  scope: memory:propose
slug: ruam-ai-scopes
source_filename: ruam-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.ruam.ai/.well-known/oauth-authorization-server\n- https://mcp.ruam.ai/.well-known/oauth-protected-resource/mcp\n- https://mcp.ruam.ai/.well-known/oauth-protected-resource/agent\ndocs: https://ruam.ai/mcp\nscopes:\n- name: ruam:read\n  resource: https://mcp.ruam.ai/mcp\n  description: Read access for chat assistants (hours, team, time off, approvals).\n- name: ruam:write\n  resource: https://mcp.ruam.ai/mcp\n  description: Changes the person confirms (time off requests, approvals); Team plan and up per ruam.ai/mcp.\n- name: agent:runs\n  resource: https://mcp.ruam.ai/agent\n  description: Coding agents log runs.\n- name: memory:read\n  resource: https://mcp.ruam.ai/agent\n  description: Advertised in protected-resource metadata; not described in docs.\n- name: memory:propose\n  resource: https://mcp.ruam.ai/agent\n  description: Advertised in protected-resource metadata; not described in docs.\n"
source_yaml_url: https://artifacts.apis.io/ruam-ai/scopes/ruam-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Time Tracking
- Timesheets
- AI Agents
- MCP
- Invoicing
- Workforce Management
- Productivity
token_bound: false
token_urls: []
---
