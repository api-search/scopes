---
authorization_urls: []
description: ''
docs: https://feedcloud.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Feed Cloud Scopes
name_suffix: OAuth Scopes
note: Personal access keys carry the documented resource scopes (chosen at Settings -> AI Access); the OAuth authorization server advertises mcp:use and offline_access for the one-click connector flow.
oauth_evidence: true
overview: 'Feed Cloud publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Feed Cloud API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Feed Cloud
provider_slug: feedcloud-io
schemes: []
scope_count: 9
scope_names:
- mcp:use
- offline_access
- account:read
- streams:read
- streams:write
- outputs:write
- team:manage
- billing:read
- support:write
scopes:
- description: Use the Feed Cloud MCP server (OAuth connector flow).
  flows: []
  scope: mcp:use
- description: Refresh tokens for the OAuth connector.
  flows: []
  scope: offline_access
- description: Read account information.
  flows: []
  scope: account:read
- description: Read inputs (streams) and their state.
  flows: []
  scope: streams:read
- description: Create and control inputs.
  flows: []
  scope: streams:write
- description: Create
  flows: []
  scope: outputs:write
- description: Invite or remove teammates.
  flows: []
  scope: team:manage
- description: Read-only billing facts (plan
  flows: []
  scope: billing:read
- description: Open support tickets.
  flows: []
  scope: support:write
slug: feedcloud-io-scopes
source_filename: feedcloud-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: searched

  source:

  - https://feedcloud.io/llms.txt

  - https://feedcloud.io/.well-known/oauth-authorization-server

  - https://feedcloud.io/.well-known/oauth-protected-resource

  docs: https://feedcloud.io/llms.txt

  note: Personal access keys carry the documented resource scopes (chosen at Settings -> AI Access); the OAuth authorization server advertises mcp:use and offline_access for the one-click connector flow.

  scopes:

  - {name: mcp:use, source: oauth-authorization-server scopes_supported, description: Use the Feed Cloud MCP server (OAuth connector flow).}

  - {name: offline_access, source: oauth-authorization-server scopes_supported, description: Refresh tokens for the OAuth connector.}

  - {name: account:read, source: llms.txt, description: Read account information.}

  - {name: streams:read, source: llms.txt, description: Read inputs (streams) and their state.}

  - {name: streams:write, source: llms.txt, description: Create and control inputs.}

  - {name: outputs:write, source: llms.txt, description: Create, edit and remove outputs to destinations.}

  - {name: team:manage, source: llms.txt, description: Invite or remove teammates.}

  - {name: billing:read, source: llms.txt, description: Read-only billing facts (plan, next payment, invoices); billing can never be changed by an agent.}

  - {name: support:write, source: llms.txt, description: Open support tickets.}

  '
source_yaml_url: https://artifacts.apis.io/feedcloud-io/scopes/feedcloud-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- SRT
- Live Streaming
- Broadcast
- Video Distribution
- Streaming
- MCP
- AI Agents
token_bound: false
token_urls: []
---
