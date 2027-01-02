---
authorization_urls: []
description: ''
docs: https://illimite.io/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: illimité Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'illimité publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the illimité API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: illimité
provider_slug: illimite-io
schemes: []
scope_count: 3
scope_names:
- boards:read
- boards:write
- offline_access
scopes:
- description: Read boards (an access key or connected app limited to reading, per the Connected apps docs).
  flows: []
  scope: boards:read
- description: Read and change boards.
  flows: []
  scope: boards:write
- description: Refresh tokens (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: illimite-io-scopes
source_filename: illimite-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://illimite.io/.well-known/oauth-authorization-server (200); https://illimite.io/.well-known/oauth-protected-resource (200)\ndocs: https://illimite.io/connect\nscopes:\n- name: boards:read\n  description: Read boards (an access key or connected app limited to reading, per the Connected apps docs).\n  source: scopes_supported in both metadata documents\n- name: boards:write\n  description: Read and change boards.\n  source: scopes_supported in both metadata documents\n- name: offline_access\n  description: Refresh tokens (grant_types_supported includes refresh_token).\n  source: authorization server scopes_supported only\n"
source_yaml_url: https://artifacts.apis.io/illimite-io/scopes/illimite-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Project Management
- Kanban
- Task Management
- MCP
- AI Agents
- Productivity
- Collaboration
token_bound: false
token_urls: []
---
