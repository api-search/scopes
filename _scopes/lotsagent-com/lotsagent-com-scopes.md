---
api_specs:
- filename: lotsagent-com-openapi-generated.yml
  format: yaml
  label: LotsAgent API
  slug: lotsagent-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotsagent-com/openapi/_ae-authored/lotsagent-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://api.lotsagent.com/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: LotsAgent Scopes
name_suffix: OAuth Scopes
note: 'Docs: "Each tool needs one permission: read, write, send, money or delete. A connection or key can use only the permissions it was given."'
oauth_evidence: true
overview: 'LotsAgent publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LotsAgent API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LotsAgent
provider_slug: lotsagent-com
schemes: []
scope_count: 6
scope_names:
- mcp:read
- mcp:write
- mcp:send
- mcp:money
- mcp:delete
- offline_access
scopes:
- description: read permission
  flows: []
  scope: mcp:read
- description: write permission
  flows: []
  scope: mcp:write
- description: send permission
  flows: []
  scope: mcp:send
- description: money permission
  flows: []
  scope: mcp:money
- description: delete permission
  flows: []
  scope: mcp:delete
- description: refresh tokens
  flows: []
  scope: offline_access
slug: lotsagent-com-scopes
source_filename: lotsagent-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: LotsAgent OAuth scopes\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://api.lotsagent.com/.well-known/oauth-protected-resource\ndocs: https://api.lotsagent.com/docs\nscopes:\n- name: mcp:read\n  description: read permission\n- name: mcp:write\n  description: write permission\n- name: mcp:send\n  description: send permission\n- name: mcp:money\n  description: money permission\n- name: mcp:delete\n  description: delete permission\n- name: offline_access\n  description: refresh tokens\nnote: 'Docs: \"Each tool needs one permission: read, write, send, money or delete. A connection or key can use only the permissions it was given.\"'\n"
source_yaml_url: https://artifacts.apis.io/lotsagent-com/scopes/lotsagent-com-scopes.yml
summary_line: 6 scopes
tags:
- AI Agents
- Agent Builder
- MCP
- Chatbots
- Knowledge Base
- Automation
- Company
token_bound: false
token_urls: []
---
