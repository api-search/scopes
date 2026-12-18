---
authorization_urls: []
description: ''
docs: https://support.joinergo.com/articles/6631055248-integrations-mcp-external-agent-tools
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ergo Scopes
name_suffix: OAuth Scopes
note: scopes_supported from the authorization-server metadata (HTTP 200). Ergo documents no resource scopes; MCP tool access is governed by the user's seat type (Standard - ask_ergo_agent, get_ergo_agent_result, query_meeting_transcripts; Notetaker - query_meeting_transcripts, search_data; Spectator - query_meeting_transcripts only).
oauth_evidence: true
overview: 'Ergo publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ergo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ergo
provider_slug: joinergo-com
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email address claim
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: joinergo-com-scopes
source_filename: joinergo-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-17''

  method: probed

  source: https://auth.joinergo.com/.well-known/oauth-authorization-server

  docs: https://support.joinergo.com/articles/6631055248-integrations-mcp-external-agent-tools

  applies_to: https://api.joinergo.com/api/mcp

  scopes:

  - {name: openid, description: OpenID Connect sign-in}

  - {name: profile, description: Basic profile claims}

  - {name: email, description: Email address claim}

  - {name: offline_access, description: Refresh tokens}

  note: scopes_supported from the authorization-server metadata (HTTP 200). Ergo documents no resource scopes; MCP tool access is governed by the user''s seat type (Standard - ask_ergo_agent, get_ergo_agent_result, query_meeting_transcripts; Notetaker - query_meeting_transcripts, search_data; Spectator - query_meeting_transcripts only).

  '
source_yaml_url: https://artifacts.apis.io/joinergo-com/scopes/joinergo-com-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Sales
- Revenue Intelligence
- Artificial Intelligence
- CRM
- Conversation Intelligence
- Sales Coaching
- Forecasting
token_bound: false
token_urls: []
---
