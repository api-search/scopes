---
api_specs:
- filename: chbt-io-openapi-generated.yml
  format: yaml
  label: ЧБТ Public API
  slug: chbt-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chbt-io/openapi/_ae-authored/chbt-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://chbt.io/help/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ЧБТ — чат-боты Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ЧБТ — чат-боты publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ЧБТ — чат-боты API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ЧБТ — чат-боты
provider_slug: chbt-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- offline_access
scopes:
- description: Read access for the MCP server (default — "По умолчанию ИИ только читает").
  flows: []
  scope: mcp:read
- description: 'Actions: drafting replies to customers and editing scenarios (the «Разрешить действия» checkbox).'
  flows: []
  scope: mcp:write
- description: Refresh tokens (listed in authorization server metadata).
  flows: []
  scope: offline_access
slug: chbt-io-scopes
source_filename: chbt-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.chbt.io/.well-known/oauth-authorization-server\n- https://app.chbt.io/.well-known/oauth-protected-resource/mcp\n- https://chbt.io/help/mcp\ndocs: https://chbt.io/help/mcp\nscopes:\n- name: mcp:read\n  description: Read access for the MCP server (default — \"По умолчанию ИИ только читает\").\n- name: mcp:write\n  description: 'Actions: drafting replies to customers and editing scenarios (the «Разрешить действия» checkbox).'\n- name: offline_access\n  description: Refresh tokens (listed in authorization server metadata).\napi_token_permissions:\n- name: 'Диалоги: запись'\n  description: Project API token right required to send messages via POST /api/v1/messages.\n  source: https://chbt.io/help/api\n"
source_yaml_url: https://artifacts.apis.io/chbt-io/scopes/chbt-io-scopes.yml
summary_line: 3 scopes
tags:
- Chatbots
- Conversational AI
- Messaging
- Telegram
- Customer Service
- Help Desk
- MCP
- Webhook
- No-Code
- Russia
token_bound: false
token_urls: []
---
