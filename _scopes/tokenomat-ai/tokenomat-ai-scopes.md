---
api_specs:
- filename: tokenomat-ai-openapi-generated.yml
  format: yaml
  label: Tokenomat Gateway
  slug: tokenomat-gateway
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenomat-ai/openapi/_ae-authored/tokenomat-ai-openapi-generated.yml
- filename: tokenomat-ai-openapi-generated.yml
  format: yaml
  label: Tokenomat REST API
  slug: tokenomat-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenomat-ai/openapi/_ae-authored/tokenomat-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://github.com/Tokenomat-ai/mcp/blob/HEAD/docs/authentication.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Tokenomat Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tokenomat publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tokenomat API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tokenomat
provider_slug: tokenomat-ai
schemes: []
scope_count: 3
scope_names:
- mcp
- offline_access
- gateway
scopes:
- description: Tool access on behalf of the signed-in user (OAuth); on an API key, required for /api/v1 read endpoints and all MCP servers.
  flows: []
  scope: mcp
- description: Request alongside mcp to receive a refresh token.
  flows: []
  scope: offline_access
- description: 'API key scope for spending the balance: the gateway, /api/media endpoints, and the media and second-opinion MCP servers.'
  flows: []
  scope: gateway
slug: tokenomat-ai-scopes
source_filename: tokenomat-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://raw.githubusercontent.com/Tokenomat-ai/mcp/HEAD/docs/authentication.md\n- https://tokenomat.ai/.well-known/oauth-authorization-server\ndocs: https://github.com/Tokenomat-ai/mcp/blob/HEAD/docs/authentication.md\nscopes:\n- name: mcp\n  kind: oauth\n  description: Tool access on behalf of the signed-in user (OAuth); on an API key, required for /api/v1 read endpoints and\n    all MCP servers.\n- name: offline_access\n  kind: oauth\n  description: Request alongside mcp to receive a refresh token.\n- name: gateway\n  kind: api-key\n  description: 'API key scope for spending the balance: the gateway, /api/media endpoints, and the media and second-opinion\n    MCP servers.'\n"
source_yaml_url: https://artifacts.apis.io/tokenomat-ai/scopes/tokenomat-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- AI Gateway
- LLM
- MCP
- Coding Agents
- Media Generation
- Text-to-Speech
token_bound: false
token_urls: []
---
