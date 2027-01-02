---
api_specs:
- filename: disvideo-ai-canvas-api-openapi.yml
  format: yaml
  label: DisVideoAI Canvas API
  slug: disvideo-ai-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-canvas-api-openapi.yml
- filename: disvideo-ai-capabilities-api-openapi.yml
  format: yaml
  label: DisVideoAI Capabilities API
  slug: disvideo-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-capabilities-api-openapi.yml
- filename: disvideo-ai-generate-api-openapi.yml
  format: yaml
  label: DisVideoAI Generate API
  slug: disvideo-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-generate-api-openapi.yml
- filename: disvideo-ai-health-api-openapi.yml
  format: yaml
  label: DisVideoAI Health API
  slug: disvideo-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-health-api-openapi.yml
- filename: disvideo-ai-me-api-openapi.yml
  format: yaml
  label: DisVideoAI Me API
  slug: disvideo-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-me-api-openapi.yml
- filename: disvideo-ai-quote-api-openapi.yml
  format: yaml
  label: DisVideoAI Quote API
  slug: disvideo-ai-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-quote-api-openapi.yml
- filename: disvideo-ai-workflows-api-openapi.yml
  format: yaml
  label: DisVideoAI Workflows API
  slug: disvideo-ai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-workflows-api-openapi.yml
authorization_urls:
- https://disvideo.ai/api/auth/oauth2/authorize
description: ''
docs: https://disvideo.ai/v1/docs
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: DisVideoAI Scopes
name_suffix: OAuth Scopes
note: 'Docs: read covers every call that only reads, POST /v1/quote included; generate covers calls that start runs or file new creations. Each operation names its scope in x-required-scope. The authorization server also offers openid, profile, email, offline_access.'
oauth_evidence: true
overview: 'DisVideoAI publishes 2 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the DisVideoAI API on a user''s behalf.


  Tokens are issued from https://disvideo.ai/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DisVideoAI
provider_slug: disvideo-ai
schemes:
- description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code flow with PKCE (S256), or client credentials for a client registered from the dashboard. Send the RFC 8707 `resource` parameter `https://disvideo.ai/v1` on the authorization and token requests: a token minted for another resource, the MCP server included, is refused here. Authorization server metadata: `https://disvideo.ai/.well-known/oauth-authorization-server`.'
  flows:
  - authorizationUrl: https://disvideo.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://disvideo.ai/api/auth/oauth2/token
  - flow: clientCredentials
    tokenUrl: https://disvideo.ai/api/auth/oauth2/token
  name: oauth2
  source: openapi/disvideo-ai-openapi.yml
scope_count: 2
scope_names:
- generate
- read
scopes:
- description: Start runs that spend credits, and file new creations in the Library.
  flows:
  - authorizationCode
  - clientCredentials
  scope: generate
- description: Read the account, models, quotes, runs, batches and the Library.
  flows:
  - authorizationCode
  - clientCredentials
  scope: read
slug: disvideo-ai-scopes
source_filename: disvideo-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/disvideo-ai-openapi.yml\n- https://disvideo.ai/v1/docs\nschemes:\n- name: oauth2\n  source: openapi/disvideo-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://disvideo.ai/api/auth/oauth2/authorize\n    tokenUrl: https://disvideo.ai/api/auth/oauth2/token\n  - flow: clientCredentials\n    tokenUrl: https://disvideo.ai/api/auth/oauth2/token\n  description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code flow with PKCE (S256), or client credentials for a client registered from the dashboard. Send the RFC 8707 `resource` parameter `https://disvideo.ai/v1` on the authorization and token requests: a token minted for another resource, the MCP server included, is refused here. Authorization server metadata: `https://disvideo.ai/.well-known/oauth-authorization-server`.'\nscopes:\n- scope: generate\n  description: Start runs that spend credits, and file new creations\
  \ in the Library.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/disvideo-ai-openapi.yml\n- scope: read\n  description: Read the account, models, quotes, runs, batches and the Library.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/disvideo-ai-openapi.yml\ndocs: https://disvideo.ai/v1/docs\nnote: 'Docs: read covers every call that only reads, POST /v1/quote included; generate covers calls that start runs or file new creations. Each operation names its scope in x-required-scope. The authorization server also offers openid, profile, email, offline_access.'\n"
source_yaml_url: https://artifacts.apis.io/disvideo-ai/scopes/disvideo-ai-scopes.yml
summary_line: 2 scopes · authorizationCode/clientCredentials
tags:
- AI Video
- Video Generation
- Image-to-Video
- Generative AI
- MCP
- Company
token_bound: false
token_urls:
- https://disvideo.ai/api/auth/oauth2/token
---
