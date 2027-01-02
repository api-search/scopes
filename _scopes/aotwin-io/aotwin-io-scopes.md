---
authorization_urls: []
description: ''
docs: https://aotwin.io/docs/mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AoTwin Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AoTwin publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AoTwin API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AoTwin
provider_slug: aotwin-io
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: 'Read-only connection: the assistant gets only the read tools (whoami, list_requests, get_request, inbox, list_projects, list_people, list_repositories, get_notification_settings, list_blocked_people).'
  flows: []
  scope: read
- description: 'Allows the change tools: create, edit, comment on, assign, set status, reopen and close tickets as the connected person, plus admin-only workspace tools. Assigning a ticket to AoTwin starts work and uses credits.'
  flows: []
  scope: write
slug: aotwin-io-scopes
source_filename: aotwin-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.aotwin.io/.well-known/oauth-protected-resource\ndocs: https://aotwin.io/docs/mcp.md\nscopes:\n- name: read\n  description: 'Read-only connection: the assistant gets only the read tools (whoami, list_requests, get_request, inbox, list_projects, list_people, list_repositories, get_notification_settings, list_blocked_people).'\n  source: https://aotwin.io/docs/mcp.md\n- name: write\n  description: 'Allows the change tools: create, edit, comment on, assign, set status, reopen and close tickets as the connected person, plus admin-only workspace tools. Assigning a ticket to AoTwin starts\n    work and uses credits.'\n  source: https://aotwin.io/docs/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/aotwin-io/scopes/aotwin-io-scopes.yml
summary_line: 2 scopes
tags:
- AI Agents
- Coding Agents
- Issue Tracking
- Jira
- Linear
- MCP
- Product Management
- Pull Requests
token_bound: false
token_urls: []
---
