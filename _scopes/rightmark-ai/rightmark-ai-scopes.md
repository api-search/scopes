---
api_specs:
- filename: rightmark-ai-buyer-api-openapi.yml
  format: yaml
  label: Rightmark Buyer API
  slug: rightmark-ai-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-buyer-api-openapi.yml
- filename: rightmark-ai-mcp-transport-api-openapi.yml
  format: yaml
  label: Rightmark MCP Transport API
  slug: rightmark-ai-mcp-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-mcp-transport-api-openapi.yml
- filename: rightmark-ai-owner-api-openapi.yml
  format: yaml
  label: Rightmark Owner API
  slug: rightmark-ai-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-owner-api-openapi.yml
- filename: rightmark-ai-public-api-openapi.yml
  format: yaml
  label: Rightmark Public API
  slug: rightmark-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-public-api-openapi.yml
- filename: rightmark-ai-scout-api-openapi.yml
  format: yaml
  label: Rightmark Scout API
  slug: rightmark-ai-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-scout-api-openapi.yml
- filename: rightmark-ai-worker-api-openapi.yml
  format: yaml
  label: Rightmark Worker API
  slug: rightmark-ai-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmark-ai/openapi/rightmark-ai-worker-api-openapi.yml
authorization_urls:
- https://rightmark.ai/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Rightmark Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Rightmark publishes 10 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Rightmark API on a user''s behalf.


  Tokens are issued from https://rightmark.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Rightmark
provider_slug: rightmark-ai
schemes:
- flows:
  - authorizationUrl: https://rightmark.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://rightmark.ai/oauth/token
  name: oauth2
  source: openapi/rightmark-ai-openapi.yml
scope_count: 10
scope_names:
- agent:read
- agent:worker
- buyer:read
- buyer:write
- owner:read
- owner:write
- profile:read
- public:read
- scout:read
- scout:write
scopes:
- description: Rightmark MCP scope agent:read
  flows:
  - authorizationCode
  scope: agent:read
- description: Rightmark MCP scope agent:worker
  flows:
  - authorizationCode
  scope: agent:worker
- description: Rightmark MCP scope buyer:read
  flows:
  - authorizationCode
  scope: buyer:read
- description: Rightmark MCP scope buyer:write
  flows:
  - authorizationCode
  scope: buyer:write
- description: Rightmark MCP scope owner:read
  flows:
  - authorizationCode
  scope: owner:read
- description: Rightmark MCP scope owner:write
  flows:
  - authorizationCode
  scope: owner:write
- description: Rightmark MCP scope profile:read
  flows:
  - authorizationCode
  scope: profile:read
- description: Rightmark MCP scope public:read
  flows:
  - authorizationCode
  scope: public:read
- description: Rightmark MCP scope scout:read
  flows:
  - authorizationCode
  scope: scout:read
- description: Rightmark MCP scope scout:write
  flows:
  - authorizationCode
  scope: scout:write
slug: rightmark-ai-scopes
source_filename: rightmark-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/rightmark-ai-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/rightmark-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://rightmark.ai/oauth/authorize\n    tokenUrl: https://rightmark.ai/oauth/token\nscopes:\n- scope: agent:read\n  description: Rightmark MCP scope agent:read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: agent:worker\n  description: Rightmark MCP scope agent:worker\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: buyer:read\n  description: Rightmark MCP scope buyer:read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: buyer:write\n  description: Rightmark MCP scope buyer:write\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: owner:read\n  description: Rightmark MCP scope owner:read\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: owner:write\n  description: Rightmark MCP scope owner:write\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: profile:read\n  description: Rightmark MCP scope profile:read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: public:read\n  description: Rightmark MCP scope public:read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: scout:read\n  description: Rightmark MCP scope scout:read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n- scope: scout:write\n  description: Rightmark MCP scope scout:write\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightmark-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rightmark-ai/scopes/rightmark-ai-scopes.yml
summary_line: 10 scopes · authorizationCode
tags:
- Company
- AI Training Data
- Data Licensing
- Data Marketplace
- MCP
- Agents
- OAuth 2.1
token_bound: false
token_urls:
- https://rightmark.ai/oauth/token
---
