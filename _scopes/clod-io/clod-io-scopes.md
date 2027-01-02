---
api_specs:
- filename: clod-io-async-requests-api-openapi.yml
  format: yaml
  label: CLōD Async requests API
  slug: clod-io-async-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-async-requests-api-openapi.yml
- filename: clod-io-audio-api-openapi.yml
  format: yaml
  label: CLōD Audio API
  slug: clod-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-audio-api-openapi.yml
- filename: clod-io-billing-api-openapi.yml
  format: yaml
  label: CLōD Billing API
  slug: clod-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-billing-api-openapi.yml
- filename: clod-io-editor-api-openapi.yml
  format: yaml
  label: CLōD Editor API
  slug: clod-io-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-editor-api-openapi.yml
- filename: clod-io-embeddings-api-openapi.yml
  format: yaml
  label: CLōD Embeddings API
  slug: clod-io-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-embeddings-api-openapi.yml
- filename: clod-io-images-api-openapi.yml
  format: yaml
  label: CLōD Images API
  slug: clod-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-images-api-openapi.yml
- filename: clod-io-inference-api-openapi.yml
  format: yaml
  label: CLōD Inference API
  slug: clod-io-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-inference-api-openapi.yml
- filename: clod-io-keys-api-openapi.yml
  format: yaml
  label: CLōD Keys API
  slug: clod-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-keys-api-openapi.yml
- filename: clod-io-models-api-openapi.yml
  format: yaml
  label: CLōD Models API
  slug: clod-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-models-api-openapi.yml
- filename: clod-io-openai-compatible-api-openapi.yml
  format: yaml
  label: CLōD Open AI Compatible API
  slug: clod-io-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-openai-compatible-api-openapi.yml
- filename: clod-io-organizations-api-openapi.yml
  format: yaml
  label: CLōD Organizations API
  slug: clod-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-organizations-api-openapi.yml
- filename: clod-io-rerank-api-openapi.yml
  format: yaml
  label: CLōD Rerank API
  slug: clod-io-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-rerank-api-openapi.yml
- filename: clod-io-usage-api-openapi.yml
  format: yaml
  label: CLōD Usage API
  slug: clod-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-usage-api-openapi.yml
- filename: clod-io-video-studio-api-openapi.yml
  format: yaml
  label: CLōD Video Studio API
  slug: clod-io-video-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-video-studio-api-openapi.yml
- filename: clod-io-videos-api-openapi.yml
  format: yaml
  label: CLōD Videos API
  slug: clod-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-videos-api-openapi.yml
- filename: clod-io-webhooks-api-openapi.yml
  format: yaml
  label: CLōD Webhooks API
  slug: clod-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-webhooks-api-openapi.yml
- filename: clod-io-chat-completions-api-openapi.yml
  format: yaml
  label: CLōD Chat Completions API
  slug: clod-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clod-io/openapi/clod-io-chat-completions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://clod.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CLōD Scopes
name_suffix: OAuth Scopes
note: The REST API uses API keys, not OAuth scopes. Keys carry a preset (api, read_only, billing, full) that the API enforces with 403 insufficient_scope; see authentication/clod-io-authentication.yml.
oauth_evidence: true
overview: 'CLōD publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the CLōD API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CLōD
provider_slug: clod-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the CLōD remote MCP server (https://api.clod.io/mcp). The only scope in scopes_supported of both the authorization server and protected resource metadata.
  flows: []
  scope: mcp
slug: clod-io-scopes
source_filename: clod-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.clod.io/.well-known/oauth-authorization-server\ndocs: https://clod.io/docs/mcp\nscopes:\n- name: mcp\n  description: Access to the CLōD remote MCP server (https://api.clod.io/mcp). The only scope in scopes_supported of both the authorization server and protected resource metadata.\n  source: https://api.clod.io/.well-known/oauth-protected-resource\nnote: The REST API uses API keys, not OAuth scopes. Keys carry a preset (api, read_only, billing, full) that the API enforces with 403 insufficient_scope; see authentication/clod-io-authentication.yml.\nkey_presets:\n- name: api\n  description: Default preset for keys created through the API.\n- name: read_only\n  description: Read-only key preset.\n- name: billing\n  description: Billing preset; may call GET /v1/usage/requests, GET /v1/billing/summary and POST /v1/billing/topups.\n- name: full\n  description: Full preset of a team owner or admin; required for key and\
  \ usage management. Cannot be created through the API.\n"
source_yaml_url: https://artifacts.apis.io/clod-io/scopes/clod-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- LLM
- Inference
- Video Generation
- Image Generation
- Text-to-Speech
- Speech-to-Text
- Embeddings
- MCP
- OpenAI-Compatible
token_bound: false
token_urls: []
---
