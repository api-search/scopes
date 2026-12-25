---
api_specs:
- filename: jurnie-io-meetings-api-openapi.yml
  format: yaml
  label: Jurnie Meetings API
  slug: jurnie-io-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-meetings-api-openapi.yml
- filename: jurnie-io-memory-api-openapi.yml
  format: yaml
  label: Jurnie Memory API
  slug: jurnie-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-memory-api-openapi.yml
- filename: jurnie-io-teamspaces-api-openapi.yml
  format: yaml
  label: Jurnie Teamspaces API
  slug: jurnie-io-teamspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-teamspaces-api-openapi.yml
authorization_urls: []
description: ''
docs: https://jurnie.ai/help/mcp-connector
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Jurnie Scopes
name_suffix: OAuth Scopes
note: scopes_supported read verbatim from both well-known documents (HTTP 200); descriptions are from the MCP connector help page, which does not name the scopes itself.
oauth_evidence: true
overview: 'Jurnie publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Jurnie API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Jurnie
provider_slug: jurnie-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read meetings with their summaries and transcripts, teamspaces, and memory (when on for the organization); search the help center.
  flows: []
  scope: mcp:read
- description: Make changes the user could make in Jurnie (meeting titles, labels, transcript and speaker fixes, notes, action items, memory pages, settings). Assistants connected before write support must reconnect and click Allow to gain it.
  flows: []
  scope: mcp:write
slug: jurnie-io-scopes
source_filename: jurnie-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.jurnie.io/.well-known/oauth-protected-resource\n- https://app.jurnie.io/.well-known/oauth-authorization-server\ndocs: https://jurnie.ai/help/mcp-connector\napplies_to: Jurnie MCP server (https://app.jurnie.io/mcp); the REST API uses personal API keys and has no scopes.\nscopes:\n- name: mcp:read\n  description: Read meetings with their summaries and transcripts, teamspaces, and memory (when on for the organization); search the help center.\n  source: https://app.jurnie.io/.well-known/oauth-protected-resource\n- name: mcp:write\n  description: Make changes the user could make in Jurnie (meeting titles, labels, transcript and speaker fixes, notes, action items, memory pages, settings). Assistants connected before write support must reconnect and click Allow to gain it.\n  source: https://app.jurnie.io/.well-known/oauth-protected-resource\nnote: scopes_supported read verbatim from both well-known documents (HTTP 200);\
  \ descriptions are from the MCP connector help page, which does not name the scopes itself.\n"
source_yaml_url: https://artifacts.apis.io/jurnie-io/scopes/jurnie-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Meetings
- Meeting Notes
- Transcription
- Artificial Intelligence
- AI Agents
- MCP
- Productivity
- CRM
token_bound: false
token_urls: []
---
