---
authorization_urls: []
description: ''
docs: https://docs.getjust.ai/reference/credentials/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: JustAI Scopes
name_suffix: OAuth Scopes
note: JustAI API keys carry Full access or Limited access per service rather than OAuth scope strings; these are the documented service access levels. Full access also reaches MCP.
oauth_evidence: true
overview: 'JustAI publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the JustAI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: JustAI
provider_slug: justai
schemes: []
scope_count: 6
scope_names:
- ingest:read
- ingest:write
- journeys:write
- catalogs:read
- catalogs:write
- full
scopes:
- description: Read looks up profiles.
  flows: []
  scope: ingest:read
- description: Write sends track, identify, and custom events.
  flows: []
  scope: ingest:write
- description: Write starts journeys through the trigger API.
  flows: []
  scope: journeys:write
- description: Read lists catalogs and their items (every GET request).
  flows: []
  scope: catalogs:read
- description: Write creates, changes, and deletes them (every POST, PUT, PATCH, and DELETE request).
  flows: []
  scope: catalogs:write
- description: Works with every JustAI API in its environment, including MCP.
  flows: []
  scope: full
slug: justai-scopes
source_filename: justai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://docs.getjust.ai/reference/credentials/\ndocs: https://docs.getjust.ai/reference/credentials/\nnote: JustAI API keys carry Full access or Limited access per service rather than OAuth scope strings; these are\n  the documented service access levels. Full access also reaches MCP.\nscopes:\n- name: ingest:read\n  service: Ingest\n  level: Read\n  description: Read looks up profiles.\n- name: ingest:write\n  service: Ingest\n  level: Write\n  description: Write sends track, identify, and custom events.\n- name: journeys:write\n  service: Journeys\n  level: Write\n  description: Write starts journeys through the trigger API.\n- name: catalogs:read\n  service: Catalogs\n  level: Read\n  description: Read lists catalogs and their items (every GET request).\n- name: catalogs:write\n  service: Catalogs\n  level: Write\n  description: Write creates, changes, and deletes them (every POST, PUT, PATCH, and DELETE request).\n- name:\
  \ full\n  service: All\n  level: Full access\n  description: Works with every JustAI API in its environment, including MCP.\nnaming_note: The scope names are our labels for the documented Service/Level pairs; the docs do not publish string\n  identifiers.\n"
source_yaml_url: https://artifacts.apis.io/justai/scopes/justai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Marketing Automation
- Lifecycle Marketing
- Email
- SMS
- Push Notifications
- Personalization
token_bound: false
token_urls: []
---
