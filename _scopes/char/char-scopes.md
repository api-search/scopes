---
authorization_urls: []
description: ''
docs: https://char.com/skills/char/references/mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Char Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Char publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Char API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Char
provider_slug: char
schemes: []
scope_count: 4
scope_names:
- char:read
- char:write
- char:delete
- char:charlie
scopes:
- description: Required. Read pages, meetings and transcripts, todos, contacts, chats, Schedules, Skills and History
  flows: []
  scope: char:read
- description: Create and edit pages, todos, contacts and projects, suggest work, and add to History
  flows: []
  scope: char:write
- description: Delete pages, contacts and todos, and merge contacts
  flows: []
  scope: char:delete
- description: Change what Charlie does on its own (Skills, Schedules), and run Schedules, which uses the user's credits
  flows: []
  scope: char:charlie
slug: char-scopes
source_filename: char-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource: https://char.com/skills/char/references/setup.md\ndocs: https://char.com/skills/char/references/mcp.md\nauthorization_server: https://auth.char.com\nscopes:\n- name: char:read\n  description: Required. Read pages, meetings and transcripts, todos, contacts, chats, Schedules, Skills and History\n  default: true\n- name: char:write\n  description: Create and edit pages, todos, contacts and projects, suggest work, and add to History\n  default: true\n- name: char:delete\n  description: Delete pages, contacts and todos, and merge contacts\n  default: false\n- name: char:charlie\n  description: Change what Charlie does on its own (Skills, Schedules), and run Schedules, which uses the user's credits\n  default: false\nstep_up: >-\n  Clients ask for char:read and char:write when they first connect. When a call needs more, it gets HTTP 403 with\n  error=\"insufficient_scope\" and a scope naming what the client holds plus what is missing;\
  \ a client that supports step-up asks the user to approve it.\n"
source_yaml_url: https://artifacts.apis.io/char/scopes/char-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI
- Productivity
- Note Taking
- Meeting Notes
- AI Agents
- Model Context Protocol
- Mac
token_bound: false
token_urls: []
---
