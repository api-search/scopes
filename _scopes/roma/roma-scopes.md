---
api_specs:
- filename: roma-agents-api-openapi.yml
  format: yaml
  label: Roma Agents API
  slug: roma-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-agents-api-openapi.yml
- filename: roma-automations-api-openapi.yml
  format: yaml
  label: Roma Automations API
  slug: roma-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-automations-api-openapi.yml
- filename: roma-chats-api-openapi.yml
  format: yaml
  label: Roma Chats API
  slug: roma-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-chats-api-openapi.yml
- filename: roma-context-api-openapi.yml
  format: yaml
  label: Roma Context API
  slug: roma-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-context-api-openapi.yml
- filename: roma-items-api-openapi.yml
  format: yaml
  label: Roma Items API
  slug: roma-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-items-api-openapi.yml
- filename: roma-lists-api-openapi.yml
  format: yaml
  label: Roma Lists API
  slug: roma-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-lists-api-openapi.yml
- filename: roma-memory-api-openapi.yml
  format: yaml
  label: Roma Memory API
  slug: roma-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-memory-api-openapi.yml
- filename: roma-search-api-openapi.yml
  format: yaml
  label: Roma Search API
  slug: roma-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-search-api-openapi.yml
- filename: roma-sharing-api-openapi.yml
  format: yaml
  label: Roma Sharing API
  slug: roma-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-sharing-api-openapi.yml
- filename: roma-trash-api-openapi.yml
  format: yaml
  label: Roma Trash API
  slug: roma-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-trash-api-openapi.yml
- filename: roma-triggers-api-openapi.yml
  format: yaml
  label: Roma Triggers API
  slug: roma-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-triggers-api-openapi.yml
authorization_urls: []
description: ''
docs: https://roma.app/developers/authentication
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Roma Scopes
name_suffix: OAuth Scopes
note: scopes_supported from the anonymous authorization-server metadata. Docs state either token acts as the whole person on their own workspace; no per-resource scopes are documented.
oauth_evidence: true
overview: 'Roma publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Roma API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Roma
provider_slug: roma
schemes: []
scope_count: 4
scope_names:
- profile
- email
- phone
- offline_access
scopes:
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: phone
- description: ''
  flows: []
  scope: offline_access
slug: roma-scopes
source_filename: roma-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: Roma OAuth scopes

  generated: ''2026-12-23''

  method: probed

  source: https://api.roma.app/oauth/.well-known/oauth-authorization-server

  docs: https://roma.app/developers/authentication

  scopes:

  - name: profile

  - name: email

  - name: phone

  - name: offline_access

  note: scopes_supported from the anonymous authorization-server metadata. Docs state either token acts as the whole person on their own workspace; no per-resource scopes are documented.

  '
source_yaml_url: https://artifacts.apis.io/roma/scopes/roma-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Productivity
- Task Management
- AI Agents
- MCP
- Automation
- Notes
- Webhook
token_bound: false
token_urls: []
---
