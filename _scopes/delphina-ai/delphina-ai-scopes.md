---
authorization_urls: []
description: ''
docs: https://docs.delphina.ai/user-settings#token-scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Delphina Scopes
name_suffix: OAuth Scopes
note: Token scopes as published in the User Settings "Token scopes" table. Tokens created on the API Key tab and the account API key have no scopes ("they can do anything you can"); a token never exceeds the holder's roles and workspaces. No OpenAPI exists, so there was nothing to derive.
oauth_evidence: true
overview: 'Delphina publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Delphina API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Delphina
provider_slug: delphina-ai
schemes: []
scope_count: 6
scope_names:
- api
- mcp
- warehouse:query
- org:admin
- git:read
- git:write
scopes:
- description: Calling the Delphina HTTP API
  flows: []
  scope: api
- description: Calling the Delphina MCP server
  flows: []
  scope: mcp
- description: Running read-only SQL against your organization's warehouse through MCP
  flows: []
  scope: warehouse:query
- description: The administrative MCP tools, within what your admin role allows
  flows: []
  scope: org:admin
- description: Cloning and fetching the source of data apps you can read
  flows: []
  scope: git:read
- description: Pushing to data apps you can edit; includes git:read
  flows: []
  scope: git:write
slug: delphina-ai-scopes
source_filename: delphina-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.delphina.ai/user-settings\ndocs: https://docs.delphina.ai/user-settings#token-scopes\nnote: >-\n  Token scopes as published in the User Settings \"Token scopes\" table. Tokens created on the API Key\n  tab and the account API key have no scopes (\"they can do anything you can\"); a token never exceeds\n  the holder's roles and workspaces. No OpenAPI exists, so there was nothing to derive.\nscopes:\n- name: api\n  description: Calling the Delphina HTTP API\n  issued_by: Not issued on its own; tokens from this tab can already do this\n- name: mcp\n  description: Calling the Delphina MCP server\n  issued_by: Create MCP token on the Connect to Delphina MCP tab\n- name: warehouse:query\n  description: Running read-only SQL against your organization's warehouse through MCP\n  issued_by: Create MCP token\n- name: org:admin\n  description: The administrative MCP tools, within what your admin role allows\n  issued_by: Create\
  \ MCP token with Standard & Administrative Tools\n- name: git:read\n  description: Cloning and fetching the source of data apps you can read\n  issued_by: Git access for a data app\n- name: git:write\n  description: Pushing to data apps you can edit; includes git:read\n  issued_by: Git access for a data app you can edit\n"
source_yaml_url: https://artifacts.apis.io/delphina-ai/scopes/delphina-ai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Artificial Intelligence
- Analytics
- Data Warehouse
- Business Intelligence
- MCP
- Text To SQL
token_bound: false
token_urls: []
---
