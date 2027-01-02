---
authorization_urls: []
description: ''
docs: https://dunjn.io/en/docs/connect-an-ai/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Dunjn Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Dunjn publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dunjn API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dunjn
provider_slug: dunjn-io
schemes: []
scope_count: 3
scope_names:
- dunjn:read
- dunjn:write
- dunjn:rag
scopes:
- description: Read access (campaigns, entities, sessions, world notes, roll tables, images).
  flows: []
  scope: dunjn:read
- description: Write access (create and edit entities, relations, sessions, encounters, notes, tags, roll tables; upload images).
  flows: []
  scope: dunjn:write
- description: Semantic search, optional and off by default.
  flows: []
  scope: dunjn:rag
slug: dunjn-io-scopes
source_filename: dunjn-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.dunjn.io/.well-known/oauth-protected-resource\n- https://dunjn.io/en/docs/connect-an-ai/\ndocs: https://dunjn.io/en/docs/connect-an-ai/\nscopes:\n- name: dunjn:read\n  description: Read access (campaigns, entities, sessions, world notes, roll tables, images).\n- name: dunjn:write\n  description: Write access (create and edit entities, relations, sessions, encounters, notes, tags, roll tables; upload images).\n- name: dunjn:rag\n  description: Semantic search, optional and off by default.\n"
source_yaml_url: https://artifacts.apis.io/dunjn-io/scopes/dunjn-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Tabletop RPG
- Games
- Wiki
- MCP
- AI Agents
- OAuth
- Game Master Tools
token_bound: false
token_urls: []
---
