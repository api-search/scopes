---
api_specs:
- filename: gildara-io-briefs-api-openapi.yml
  format: yaml
  label: Gildara Briefs API
  slug: gildara-io-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gildara-io/openapi/gildara-io-briefs-api-openapi.yml
- filename: gildara-io-prompts-api-openapi.yml
  format: yaml
  label: Gildara Prompts API
  slug: gildara-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gildara-io/openapi/gildara-io-prompts-api-openapi.yml
authorization_urls: []
description: ''
docs: https://gildara.io/api/v1/discover
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Gildara Scopes
name_suffix: OAuth Scopes
note: Scopes apply to pvk_ API keys and to OAuth tokens; https://gildara.io/.well-known/oauth-authorization-server advertises 12 of them (keys:manage is API-key only). Presets (read-only etc.) in the discover document.
oauth_evidence: true
overview: 'Gildara publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gildara API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gildara
provider_slug: gildara-io
schemes: []
scope_count: 13
scope_names:
- prompts:read
- prompts:write
- prompts:run
- versions:read
- versions:write
- templates:read
- sharing:write
- team:read
- team:write
- keys:manage
- briefs:dispatch
- briefs:retrieve
- briefs:submit_result
scopes:
- description: List and read prompts
  flows: []
  scope: prompts:read
- description: Create, update, and delete prompts
  flows: []
  scope: prompts:write
- description: Execute prompts through AI
  flows: []
  scope: prompts:run
- description: Read prompt version history
  flows: []
  scope: versions:read
- description: Create new prompt versions
  flows: []
  scope: versions:write
- description: List and read templates
  flows: []
  scope: templates:read
- description: Share prompts with other users
  flows: []
  scope: sharing:write
- description: Read team prompts and members
  flows: []
  scope: team:read
- description: Manage team membership and settings
  flows: []
  scope: team:write
- description: Create and revoke API keys
  flows: []
  scope: keys:manage
- description: Create and dispatch briefs to assigned agents
  flows: []
  scope: briefs:dispatch
- description: Fetch dispatched briefs assigned to this agent
  flows: []
  scope: briefs:retrieve
- description: Submit a result for a brief assigned to this agent
  flows: []
  scope: briefs:submit_result
slug: gildara-io-scopes
source_filename: gildara-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://gildara.io/api/v1/discover\ndocs: https://gildara.io/api/v1/discover\nscopes:\n- name: prompts:read\n  description: List and read prompts\n- name: prompts:write\n  description: Create, update, and delete prompts\n- name: prompts:run\n  description: Execute prompts through AI\n- name: versions:read\n  description: Read prompt version history\n- name: versions:write\n  description: Create new prompt versions\n- name: templates:read\n  description: List and read templates\n- name: sharing:write\n  description: Share prompts with other users\n- name: team:read\n  description: Read team prompts and members\n- name: team:write\n  description: Manage team membership and settings\n- name: keys:manage\n  description: Create and revoke API keys\n- name: briefs:dispatch\n  description: Create and dispatch briefs to assigned agents\n- name: briefs:retrieve\n  description: Fetch dispatched briefs assigned to this agent\n- name:\
  \ briefs:submit_result\n  description: Submit a result for a brief assigned to this agent\nnote: Scopes apply to pvk_ API keys and to OAuth tokens; https://gildara.io/.well-known/oauth-authorization-server\n  advertises 12 of them (keys:manage is API-key only). Presets (read-only etc.) in the discover document.\n"
source_yaml_url: https://artifacts.apis.io/gildara-io/scopes/gildara-io-scopes.yml
summary_line: 13 scopes
tags:
- Company
- Prompt Management
- AI Agents
- MCP
- Prompt Engineering
- Agent Infrastructure
- LLM Operations
token_bound: false
token_urls: []
---
