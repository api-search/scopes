---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Kilvin Scopes
name_suffix: OAuth Scopes
note: 'Scope names read verbatim from scopes_supported in Kilvin''s RFC 9728 protected-resource metadata (Kilvin API: 30, Kilvin MCP: 12) and RFC 8414 authorization-server metadata (31). Kilvin publishes no scope descriptions, so none are given here.'
oauth_evidence: true
overview: 'Kilvin publishes 31 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kilvin API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kilvin
provider_slug: kilvin
schemes:
- authorizationUrl: https://desktop.kilvin.ai/api/auth/oauth2/authorize
  name: Kilvin OAuth 2.0
  tokenUrl: https://desktop.kilvin.ai/api/auth/oauth2/token
  type: oauth2
scope_count: 31
scope_names:
- members.read
- members.manage
- groups.read
- groups.manage
- grants.read
- grants.manage
- activity.read
- security.manage
- usage.read
- billing.read
- billing.manage
- files.read
- files.manage
- connectors.read
- connectors.use
- connectors.manage
- settings.manage
- drafts.author
- catalog.manage
- templates.author
- templates.manage
- data:read
- data:create
- data:update
- data:delete
- files:read
- files:write
- files:manage
- apps:all
- offline_access
- functions:call
scopes:
- description: ''
  flows: []
  scope: members.read
- description: ''
  flows: []
  scope: members.manage
- description: ''
  flows: []
  scope: groups.read
- description: ''
  flows: []
  scope: groups.manage
- description: ''
  flows: []
  scope: grants.read
- description: ''
  flows: []
  scope: grants.manage
- description: ''
  flows: []
  scope: activity.read
- description: ''
  flows: []
  scope: security.manage
- description: ''
  flows: []
  scope: usage.read
- description: ''
  flows: []
  scope: billing.read
- description: ''
  flows: []
  scope: billing.manage
- description: ''
  flows: []
  scope: files.read
- description: ''
  flows: []
  scope: files.manage
- description: ''
  flows: []
  scope: connectors.read
- description: ''
  flows: []
  scope: connectors.use
- description: ''
  flows: []
  scope: connectors.manage
- description: ''
  flows: []
  scope: settings.manage
- description: ''
  flows: []
  scope: drafts.author
- description: ''
  flows: []
  scope: catalog.manage
- description: ''
  flows: []
  scope: templates.author
- description: ''
  flows: []
  scope: templates.manage
- description: ''
  flows: []
  scope: data:read
- description: ''
  flows: []
  scope: data:create
- description: ''
  flows: []
  scope: data:update
- description: ''
  flows: []
  scope: data:delete
- description: ''
  flows: []
  scope: files:read
- description: ''
  flows: []
  scope: files:write
- description: ''
  flows: []
  scope: files:manage
- description: ''
  flows: []
  scope: apps:all
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: functions:call
slug: kilvin-scopes
source_filename: kilvin-scopes.yml
source_heading: OAuth Scopes
source_url: https://desktop.kilvin.ai/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: https://desktop.kilvin.ai/.well-known/oauth-protected-resource\nsources:\n- https://desktop.kilvin.ai/.well-known/oauth-protected-resource\n- https://desktop.kilvin.ai/.well-known/oauth-protected-resource/api/mcp\n- https://desktop.kilvin.ai/.well-known/oauth-authorization-server\ndocs: null\nnote: 'Scope names read verbatim from scopes_supported in Kilvin''s RFC 9728 protected-resource metadata (Kilvin\n  API: 30, Kilvin MCP: 12) and RFC 8414 authorization-server metadata (31). Kilvin publishes no scope descriptions,\n  so none are given here.'\nschemes:\n- name: Kilvin OAuth 2.0\n  type: oauth2\n  authorizationUrl: https://desktop.kilvin.ai/api/auth/oauth2/authorize\n  tokenUrl: https://desktop.kilvin.ai/api/auth/oauth2/token\nscopes:\n- name: members.read\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: members.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name:\
  \ groups.read\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: groups.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: grants.read\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: grants.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: activity.read\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: security.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: usage.read\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: billing.read\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: billing.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: files.read\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: files.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: connectors.read\n  resources:\n\
  \  - Kilvin API\n  in_authorization_server: true\n- name: connectors.use\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: connectors.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: settings.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: drafts.author\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: catalog.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: templates.author\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: templates.manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: data:read\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: data:create\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: data:update\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: data:delete\n  resources:\n\
  \  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: files:read\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: files:write\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: files:manage\n  resources:\n  - Kilvin API\n  in_authorization_server: true\n- name: apps:all\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: offline_access\n  resources:\n  - Kilvin API\n  - Kilvin MCP\n  in_authorization_server: true\n- name: functions:call\n  resources:\n  - Kilvin MCP\n  in_authorization_server: true\n"
source_yaml_url: https://artifacts.apis.io/kilvin/scopes/kilvin-scopes.yml
summary_line: 31 scopes
tags:
- Company
- Artificial Intelligence
- Internal Tools
- App Hosting
- Collaboration
- Low Code
- Y Combinator
token_bound: false
token_urls: []
---
