---
api_specs:
- filename: usecircles-app-connect-api-openapi.yml
  format: yaml
  label: Circles Connect API
  slug: usecircles-app-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-connect-api-openapi.yml
- filename: usecircles-app-media-api-openapi.yml
  format: yaml
  label: Circles Media API
  slug: usecircles-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-media-api-openapi.yml
- filename: usecircles-app-reads-api-openapi.yml
  format: yaml
  label: Circles Reads API
  slug: usecircles-app-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-reads-api-openapi.yml
- filename: usecircles-app-targets-api-openapi.yml
  format: yaml
  label: Circles Targets API
  slug: usecircles-app-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-targets-api-openapi.yml
- filename: usecircles-app-writes-api-openapi.yml
  format: yaml
  label: Circles Writes API
  slug: usecircles-app-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-writes-api-openapi.yml
authorization_urls: []
description: ''
docs: https://usecircles.app/en/api-mcp-docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Circles Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Circles publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Circles API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Circles
provider_slug: usecircles-app
schemes: []
scope_count: 3
scope_names:
- chats:read
- media:read
- chats:send
scopes:
- description: Read the chats the person has opened to agents (list, search, catch-up, people, documents, group members, message details). A chat missing from `allowed_chats` cannot be read even with this scope.
  flows: []
  scope: chats:read
- description: Open files from readable chats via `get_media` and the `/media/{ref}/content` endpoint. The `get_media` tool is listed to an MCP caller only when this scope is granted.
  flows: []
  scope: media:read
- description: Send messages, replies and reactions in chats the person has opened for sending. The `send` tool is listed only when this scope is granted and somewhere is open for sending; every call is rechecked against the chat's level, the plan and the agent's permission at that moment.
  flows: []
  scope: chats:send
slug: usecircles-app-scopes
source_filename: usecircles-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Circles OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://usecircles.app/en/api-mcp-docs\ndocs: https://usecircles.app/en/api-mcp-docs\nscopes:\n- name: chats:read\n  description: Read the chats the person has opened to agents (list, search, catch-up,\n    people, documents, group members, message details). A chat missing from `allowed_chats`\n    cannot be read even with this scope.\n- name: media:read\n  description: Open files from readable chats via `get_media` and the `/media/{ref}/content`\n    endpoint. The `get_media` tool is listed to an MCP caller only when this scope\n    is granted.\n- name: chats:send\n  description: Send messages, replies and reactions in chats the person has opened\n    for sending. The `send` tool is listed only when this scope is granted and somewhere\n    is open for sending; every call is rechecked against the chat's level, the plan\n    and the agent's permission at that moment.\nconsent:\n  description: Consent\
  \ runs on Circles' own page. Every box starts ticked; the person\n    unticks `chats:send` to connect a read-only agent. The client receives only what\n    the person leaves ticked, whatever it requested.\nenforcement:\n  description: Chat levels (hidden, read, read-and-send) are re-read on every request.\n    Scope narrows access; it never widens it.\nsources_of_truth:\n- https://app.usecircles.app/.well-known/oauth-protected-resource\n- https://app.usecircles.app/.well-known/oauth-authorization-server\n- https://usecircles.app/.well-known/mcp/server-card.json\n"
source_yaml_url: https://artifacts.apis.io/usecircles-app/scopes/usecircles-app-scopes.yml
summary_line: 3 scopes
tags:
- WhatsApp
- Messaging
- AI Assistant
- MCP
- OAuth
- Chat
- Voice Transcription
- Personal Messaging
- Remote MCP Server
token_bound: false
token_urls: []
---
