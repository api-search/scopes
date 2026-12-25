---
authorization_urls: []
description: ''
docs: https://estimay.io/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Estimay Scopes
name_suffix: OAuth Scopes
note: Scopes for the MCP server's OAuth 2.1 authorization server; no OpenAPI exists to derive from.
oauth_evidence: true
overview: 'Estimay publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Estimay API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Estimay
provider_slug: estimay-io
schemes: []
scope_count: 2
scope_names:
- rooms:read
- rooms:write
scopes:
- description: 'Reading the rooms the person is in, with the READ tools: list_rooms, get_room, show_room, wait_for_change, room_insights, export_results. A read-only connection is offered only these, the prompts and the room resources.'
  flows: []
  scope: rooms:read
- description: Every tool. Asked for by default; the person can still choose Read only.
  flows: []
  scope: rooms:write
slug: estimay-io-scopes
source_filename: estimay-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://estimay.io/developers\ndocs: https://estimay.io/developers\nnote: Scopes for the MCP server's OAuth 2.1 authorization server; no OpenAPI exists to derive from.\nscopes:\n- name: rooms:read\n  description: 'Reading the rooms the person is in, with the READ tools: list_rooms, get_room, show_room, wait_for_change, room_insights, export_results. A read-only connection is offered only these, the prompts and the room resources.'\n  tools: [list_rooms, get_room, show_room, wait_for_change, room_insights, export_results]\n- name: rooms:write\n  description: Every tool. Asked for by default; the person can still choose Read only.\n"
source_yaml_url: https://artifacts.apis.io/estimay-io/scopes/estimay-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Planning Poker
- Scrum
- Agile
- Estimation
- Project Management
- MCP
- AI Agents
- Jira
token_bound: false
token_urls: []
---
