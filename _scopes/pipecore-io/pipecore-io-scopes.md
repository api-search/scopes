---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Pipecore Scopes
name_suffix: OAuth Scopes
note: Scope names read from the served RFC 9728 protected-resource and RFC 8414 authorization-server metadata; the provider publishes no per-scope descriptions.
oauth_evidence: true
overview: 'Pipecore publishes 15 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pipecore API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pipecore
provider_slug: pipecore-io
schemes: []
scope_count: 15
scope_names:
- projects:read
- projects:write
- apps:read
- apps:write
- git:read
- git:write
- logs:read
- env:read
- env:create
- env:write
- integrations:read
- integrations:write
- db:read
- db:write
- ssh:exec
scopes:
- description: ''
  flows: []
  scope: projects:read
- description: ''
  flows: []
  scope: projects:write
- description: ''
  flows: []
  scope: apps:read
- description: ''
  flows: []
  scope: apps:write
- description: ''
  flows: []
  scope: git:read
- description: ''
  flows: []
  scope: git:write
- description: ''
  flows: []
  scope: logs:read
- description: ''
  flows: []
  scope: env:read
- description: ''
  flows: []
  scope: env:create
- description: ''
  flows: []
  scope: env:write
- description: ''
  flows: []
  scope: integrations:read
- description: ''
  flows: []
  scope: integrations:write
- description: ''
  flows: []
  scope: db:read
- description: ''
  flows: []
  scope: db:write
- description: ''
  flows: []
  scope: ssh:exec
slug: pipecore-io-scopes
source_filename: pipecore-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.pipecore.io/.well-known/oauth-protected-resource\nresource: https://api.pipecore.io/mcp\nauthorization_server: https://api.pipecore.io\nscopes:\n- name: projects:read\n  description: null\n- name: projects:write\n  description: null\n- name: apps:read\n  description: null\n- name: apps:write\n  description: null\n- name: git:read\n  description: null\n- name: git:write\n  description: null\n- name: logs:read\n  description: null\n- name: env:read\n  description: null\n- name: env:create\n  description: null\n- name: env:write\n  description: null\n- name: integrations:read\n  description: null\n- name: integrations:write\n  description: null\n- name: db:read\n  description: null\n- name: db:write\n  description: null\n- name: ssh:exec\n  description: null\nnote: Scope names read from the served RFC 9728 protected-resource and RFC 8414 authorization-server metadata; the provider publishes no per-scope descriptions.\n"
source_yaml_url: https://artifacts.apis.io/pipecore-io/scopes/pipecore-io-scopes.yml
summary_line: 15 scopes
tags:
- Company
- Platform-as-a-Service
- Deployment
- Hosting
- MCP
- AI Agents
- Database
- DevOps
- Russia
token_bound: false
token_urls: []
---
