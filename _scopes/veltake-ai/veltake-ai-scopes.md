---
api_specs:
- filename: veltake-ai-account-api-openapi.yml
  format: yaml
  label: Veltake AI Account API
  slug: veltake-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-account-api-openapi.yml
- filename: veltake-ai-chat-api-openapi.yml
  format: yaml
  label: Veltake AI Chat API
  slug: veltake-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-chat-api-openapi.yml
- filename: veltake-ai-models-api-openapi.yml
  format: yaml
  label: Veltake AI Models API
  slug: veltake-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-models-api-openapi.yml
- filename: veltake-ai-predictions-api-openapi.yml
  format: yaml
  label: Veltake AI Predictions API
  slug: veltake-ai-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-predictions-api-openapi.yml
- filename: veltake-ai-uploads-api-openapi.yml
  format: yaml
  label: Veltake AI Uploads API
  slug: veltake-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-uploads-api-openapi.yml
- filename: veltake-ai-webhooks-api-openapi.yml
  format: yaml
  label: Veltake AI Webhooks API
  slug: veltake-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veltake-ai/openapi/veltake-ai-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://veltake.ai/en/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Veltake AI Scopes
name_suffix: OAuth Scopes
note: The REST API (api.veltake.ai/v1) uses API keys, not OAuth. OAuth 2.1 scopes apply to the two MCP servers; each rung implies the ones below it.
oauth_evidence: true
overview: 'Veltake AI publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Veltake AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Veltake AI
provider_slug: veltake-ai
schemes: []
scope_count: 7
scope_names:
- studio:read
- studio:write
- studio:spend
- studio
- design:read
- design:write
- design:spend
scopes:
- description: the read-only tools
  flows: []
  scope: studio:read
- description: changes that cost nothing — a project, the agent edits, an export
  flows: []
  scope: studio:write
- description: starting a paid run, always at a quoted price, and letting the agent run on the conversation standing budget
  flows: []
  scope: studio:spend
- description: bare studio is accepted as the whole ladder
  flows: []
  scope: studio
- description: Design connector read rung
  flows: []
  scope: design:read
- description: Design connector write rung
  flows: []
  scope: design:write
- description: Design connector paid tools, run only at the exact total they were quoted
  flows: []
  scope: design:spend
slug: veltake-ai-scopes
source_filename: veltake-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://veltake.ai/llms-mcp.txt\n- https://veltake.ai/llms-mcp-design.txt\n- https://veltake.ai/.well-known/oauth-protected-resource\n- https://mcp.veltake.ai/.well-known/oauth-protected-resource\ndocs: https://veltake.ai/en/mcp\nnote: The REST API (api.veltake.ai/v1) uses API keys, not OAuth. OAuth 2.1 scopes\n  apply to the two MCP servers; each rung implies the ones below it.\nscopes:\n- name: studio:read\n  server: https://veltake.ai/v1/mcp\n  description: the read-only tools\n- name: studio:write\n  server: https://veltake.ai/v1/mcp\n  description: changes that cost nothing — a project, the agent edits, an export\n- name: studio:spend\n  server: https://veltake.ai/v1/mcp\n  description: starting a paid run, always at a quoted price, and letting the agent\n    run on the conversation standing budget\n- name: studio\n  server: https://veltake.ai/v1/mcp\n  description: bare studio is accepted as the whole ladder\n- name:\
  \ design:read\n  server: https://mcp.veltake.ai/mcp\n  description: Design connector read rung\n- name: design:write\n  server: https://mcp.veltake.ai/mcp\n  description: Design connector write rung\n- name: design:spend\n  server: https://mcp.veltake.ai/mcp\n  description: Design connector paid tools, run only at the exact total they were\n    quoted\n"
source_yaml_url: https://artifacts.apis.io/veltake-ai/scopes/veltake-ai-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video Generation
- Image Generation
- MCP
- Media
token_bound: false
token_urls: []
---
