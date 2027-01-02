---
api_specs:
- filename: munito-ai-audio-api-openapi.yml
  format: yaml
  label: Munito AI Audio API
  slug: munito-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-audio-api-openapi.yml
- filename: munito-ai-completions-api-openapi.yml
  format: yaml
  label: Munito AI Completions API
  slug: munito-ai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-completions-api-openapi.yml
- filename: munito-ai-decisions-api-openapi.yml
  format: yaml
  label: Munito AI Decisions API
  slug: munito-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-decisions-api-openapi.yml
- filename: munito-ai-embeddings-api-openapi.yml
  format: yaml
  label: Munito AI Embeddings API
  slug: munito-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-embeddings-api-openapi.yml
- filename: munito-ai-messages-api-openapi.yml
  format: yaml
  label: Munito AI Messages API
  slug: munito-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-messages-api-openapi.yml
- filename: munito-ai-models-api-openapi.yml
  format: yaml
  label: Munito AI Models API
  slug: munito-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-models-api-openapi.yml
- filename: munito-ai-ocr-api-openapi.yml
  format: yaml
  label: Munito AI OCR API
  slug: munito-ai-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-ocr-api-openapi.yml
- filename: munito-ai-responses-api-openapi.yml
  format: yaml
  label: Munito AI Responses API
  slug: munito-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-responses-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.munito.ai/security#api-keys-and-permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Munito AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Munito AI publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Munito AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Munito AI
provider_slug: munito-ai
schemes: []
scope_count: 6
scope_names:
- inference
- admin:read
- secrets:manage
- secrets:use
- mcp.read
- mcp.create_api_keys
scopes:
- description: Use the inference API at https://api.munito.ai/inference/v1. Create and use sandboxes.
  flows: []
  scope: inference
- description: Read the organization, members, keys, usage, spend limits and models through the Admin API. Only owners and admins can mint a key with this bit.
  flows: []
  scope: admin:read
- description: Add, replace, delete and list the secrets of the workspace, and read their history.
  flows: []
  scope: secrets:manage
- description: List the secrets of the workspace and give them to sandboxes and to commands.
  flows: []
  scope: secrets:use
- description: 'MCP always-on: read your account, members, usage analytics, API keys, spend limits, models.'
  flows: []
  scope: mcp.read
- description: 'MCP opt-in: create API keys with the permissions the job needs. Off until the user ticks it. The server cannot revoke a key, change a limit or delete data.'
  flows: []
  scope: mcp.create_api_keys
slug: munito-ai-scopes
source_filename: munito-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.munito.ai/security\ndocs: https://docs.munito.ai/security#api-keys-and-permissions\nsummary: |\n  Munito AI does not expose OAuth 2.0 scopes on its REST API (keys are opaque\n  bearer tokens issued in the console). It DOES publish a fine-grained\n  API-key permission set that behaves as scope-equivalent authorisation\n  bits. The remote MCP server at https://api.munito.ai/mcp/v1 uses OAuth and\n  surfaces a two-value consent set (Read / Create API keys) backed by the\n  same permission vocabulary.\nauth_model: api-key-permissions (REST) + OAuth consent (MCP)\nscopes:\n- name: inference\n  type: api-key-permission\n  description: Use the inference API at https://api.munito.ai/inference/v1. Create and use sandboxes.\n- name: admin:read\n  type: api-key-permission\n  description: Read the organization, members, keys, usage, spend limits and models through the Admin API. Only owners and admins can mint a key with this\
  \ bit.\n- name: secrets:manage\n  type: api-key-permission\n  description: Add, replace, delete and list the secrets of the workspace, and read their history.\n- name: secrets:use\n  type: api-key-permission\n  description: List the secrets of the workspace and give them to sandboxes and to commands.\n- name: mcp.read\n  type: mcp-consent\n  description: 'MCP always-on: read your account, members, usage analytics, API keys, spend limits, models.'\n- name: mcp.create_api_keys\n  type: mcp-consent\n  description: 'MCP opt-in: create API keys with the permissions the job needs. Off until the user ticks it. The server cannot revoke a key, change a limit or delete data.'\nnotes:\n- 'A key with no admin bit calling the Admin API gets 403 with the message `This API key does not have the admin:read permission.`'\n- 'A key without the needed secrets bit gets 403 with code `secrets_forbidden`.'\n- 'The MCP assistant acts as the signed-in user with the user''s role in the organization.'\n"
source_yaml_url: https://artifacts.apis.io/munito-ai/scopes/munito-ai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Artificial Intelligence
- Inference
- Open Source
- GDPR
- LLM
- Sandbox
- Europe
- GPU
- Y Combinator
token_bound: false
token_urls: []
---
