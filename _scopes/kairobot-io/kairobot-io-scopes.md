---
authorization_urls: []
description: ''
docs: https://kairobot.io/agents.md#permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Kairobot Scopes
name_suffix: OAuth Scopes
note: Same scopes apply to the MCP server (OAuth 2.1) and REST API keys.
oauth_evidence: true
overview: 'Kairobot publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kairobot API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kairobot
provider_slug: kairobot-io
schemes: []
scope_count: 4
scope_names:
- kairobot.read
- kairobot.write
- kairobot.send
- kairobot.contacts
scopes:
- description: See events, programs, venues, who answered, candidate times (always included)
  flows: []
  scope: kairobot.read
- description: Create and edit drafts — nothing is sent to anyone
  flows: []
  scope: kairobot.write
- description: Send invitations, reminders, confirmations, results — each after a preview
  flows: []
  scope: kairobot.send
- description: See guests' email addresses and phone numbers (masked otherwise)
  flows: []
  scope: kairobot.contacts
slug: kairobot-io-scopes
source_filename: kairobot-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://kairobot.io/agents.md\ndocs: https://kairobot.io/agents.md#permissions\nnote: Same scopes apply to the MCP server (OAuth 2.1) and REST API keys.\nscopes:\n- name: kairobot.read\n  description: See events, programs, venues, who answered, candidate times (always included)\n- name: kairobot.write\n  description: Create and edit drafts — nothing is sent to anyone\n- name: kairobot.send\n  description: Send invitations, reminders, confirmations, results — each after a preview\n- name: kairobot.contacts\n  description: See guests' email addresses and phone numbers (masked otherwise)\nexcluded_capabilities: No app can delete events, programs or venues, change billing, close the account or manage connected apps. Every change an app makes is logged for the organizer.\n"
source_yaml_url: https://artifacts.apis.io/kairobot-io/scopes/kairobot-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Scheduling
- Group Scheduling
- Calendar
- Events
- Tournaments
- MCP
- AI Assistants
token_bound: false
token_urls: []
---
