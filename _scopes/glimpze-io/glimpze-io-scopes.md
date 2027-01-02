---
api_specs:
- filename: glimpze-io-public-api-openapi.yml
  format: yaml
  label: Glimpze Public API
  slug: glimpze-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimpze-io/openapi/glimpze-io-public-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.glimpze.io/docs/rest-api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Glimpze Scopes
name_suffix: OAuth Scopes
note: Scopes are carried by project API keys (not an OAuth2 securityScheme). The docs table documents seven scopes; the OpenAPI security requirements name the full set below. "Write scopes do not include read."
oauth_evidence: true
overview: 'Glimpze publishes 37 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Glimpze API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Glimpze
provider_slug: glimpze-io
schemes: []
scope_count: 37
scope_names:
- ai:preview
- ai:read
- ai:write
- analytics:export
- analytics:read
- automation:read
- automation:write
- availability:read
- availability:write
- billing:read
- calls:read
- conversations:read
- conversations:write
- integrations:read
- integrations:write
- knowledge:read
- knowledge:write
- notifications:read
- notifications:write
- profile:read
- profile:write
- projects:read
- projects:write
- recordings:delete
- recordings:playback
- recordings:read
- settings:read
- settings:write
- summaries:read
- team:read
- team:write
- transcripts:read
- visitors:delete
- visitors:read
- visitors:write
- widgets:read
- widgets:write
scopes:
- description: ''
  flows: []
  scope: ai:preview
- description: ''
  flows: []
  scope: ai:read
- description: ''
  flows: []
  scope: ai:write
- description: ''
  flows: []
  scope: analytics:export
- description: The analytics rollup for a time window
  flows: []
  scope: analytics:read
- description: ''
  flows: []
  scope: automation:read
- description: ''
  flows: []
  scope: automation:write
- description: Live agent availability
  flows: []
  scope: availability:read
- description: ''
  flows: []
  scope: availability:write
- description: ''
  flows: []
  scope: billing:read
- description: Call history, one call, recording metadata
  flows: []
  scope: calls:read
- description: List conversations, read one, read its messages
  flows: []
  scope: conversations:read
- description: Send a message, mark a conversation handled
  flows: []
  scope: conversations:write
- description: ''
  flows: []
  scope: integrations:read
- description: ''
  flows: []
  scope: integrations:write
- description: ''
  flows: []
  scope: knowledge:read
- description: ''
  flows: []
  scope: knowledge:write
- description: ''
  flows: []
  scope: notifications:read
- description: ''
  flows: []
  scope: notifications:write
- description: ''
  flows: []
  scope: profile:read
- description: ''
  flows: []
  scope: profile:write
- description: ''
  flows: []
  scope: projects:read
- description: ''
  flows: []
  scope: projects:write
- description: ''
  flows: []
  scope: recordings:delete
- description: ''
  flows: []
  scope: recordings:playback
- description: ''
  flows: []
  scope: recordings:read
- description: ''
  flows: []
  scope: settings:read
- description: ''
  flows: []
  scope: settings:write
- description: ''
  flows: []
  scope: summaries:read
- description: ''
  flows: []
  scope: team:read
- description: ''
  flows: []
  scope: team:write
- description: ''
  flows: []
  scope: transcripts:read
- description: ''
  flows: []
  scope: visitors:delete
- description: List visitors, read a profile, read an activity timeline
  flows: []
  scope: visitors:read
- description: Update a visitor's name and email, add an internal note
  flows: []
  scope: visitors:write
- description: ''
  flows: []
  scope: widgets:read
- description: ''
  flows: []
  scope: widgets:write
slug: glimpze-io-scopes
source_filename: glimpze-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.glimpze.io/docs/rest-api\ndocs: https://www.glimpze.io/docs/rest-api\nname: Glimpze API key scopes\nnote: Scopes are carried by project API keys (not an OAuth2 securityScheme). The docs table documents seven scopes; the OpenAPI security requirements name the full set below. \"Write scopes do not include\n  read.\"\nscopes:\n- name: ai:preview\n  operations: 5\n- name: ai:read\n  operations: 3\n- name: ai:write\n  operations: 4\n- name: analytics:export\n  operations: 3\n- name: analytics:read\n  operations: 6\n  description: The analytics rollup for a time window\n  documented: true\n- name: automation:read\n  operations: 4\n- name: automation:write\n  operations: 3\n- name: availability:read\n  operations: 3\n  description: Live agent availability\n  documented: true\n- name: availability:write\n  operations: 2\n- name: billing:read\n  operations: 2\n- name: calls:read\n  operations: 7\n  description: Call history,\
  \ one call, recording metadata\n  documented: true\n- name: conversations:read\n  operations: 7\n  description: List conversations, read one, read its messages\n  documented: true\n- name: conversations:write\n  operations: 7\n  description: Send a message, mark a conversation handled\n  documented: true\n- name: integrations:read\n  operations: 5\n- name: integrations:write\n  operations: 10\n- name: knowledge:read\n  operations: 10\n- name: knowledge:write\n  operations: 10\n- name: notifications:read\n  operations: 2\n- name: notifications:write\n  operations: 1\n- name: profile:read\n  operations: 2\n- name: profile:write\n  operations: 4\n- name: projects:read\n  operations: 7\n- name: projects:write\n  operations: 8\n- name: recordings:delete\n  operations: 2\n- name: recordings:playback\n  operations: 1\n- name: recordings:read\n  operations: 2\n- name: settings:read\n  operations: 3\n- name: settings:write\n  operations: 4\n- name: summaries:read\n  operations: 6\n- name: team:read\n\
  \  operations: 4\n- name: team:write\n  operations: 14\n- name: transcripts:read\n  operations: 4\n- name: visitors:delete\n  operations: 2\n- name: visitors:read\n  operations: 7\n  description: List visitors, read a profile, read an activity timeline\n  documented: true\n- name: visitors:write\n  operations: 8\n  description: Update a visitor's name and email, add an internal note\n  documented: true\n- name: widgets:read\n  operations: 8\n- name: widgets:write\n  operations: 14\n"
source_yaml_url: https://artifacts.apis.io/glimpze-io/scopes/glimpze-io-scopes.yml
summary_line: 37 scopes
tags:
- Company
- Live Chat
- Video Chat
- Customer Service
- Conversational AI
- Sales Engagement
- Website Widgets
- MCP
token_bound: false
token_urls: []
---
