---
api_specs:
- filename: ragjur-ai-alertas-api-openapi.yml
  format: yaml
  label: RAGJur Alertas API
  slug: ragjur-ai-alertas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-alertas-api-openapi.yml
- filename: ragjur-ai-busca-api-openapi.yml
  format: yaml
  label: RAGJur Busca API
  slug: ragjur-ai-busca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-busca-api-openapi.yml
- filename: ragjur-ai-classifica-o-api-openapi.yml
  format: yaml
  label: RAGJur Classificação API
  slug: ragjur-ai-classifica-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-classifica-o-api-openapi.yml
- filename: ragjur-ai-djen-api-openapi.yml
  format: yaml
  label: RAGJur DJEN API
  slug: ragjur-ai-djen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-djen-api-openapi.yml
- filename: ragjur-ai-ia-api-openapi.yml
  format: yaml
  label: RAGJur IA API
  slug: ragjur-ai-ia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-ia-api-openapi.yml
- filename: ragjur-ai-jurimetria-api-openapi.yml
  format: yaml
  label: RAGJur Jurimetria API
  slug: ragjur-ai-jurimetria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-jurimetria-api-openapi.yml
- filename: ragjur-ai-sistema-api-openapi.yml
  format: yaml
  label: RAGJur Sistema API
  slug: ragjur-ai-sistema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-sistema-api-openapi.yml
authorization_urls:
- https://mcp.ragjur.ai/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: RAGJur Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'RAGJur publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the RAGJur API on a user''s behalf.


  Tokens are issued from https://mcp.ragjur.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RAGJur
provider_slug: ragjur-ai
schemes:
- description: OAuth 2.1 (PKCE S256, DCR RFC 7591, metadata RFC 8414/9728) do servidor MCP. Escopo único `ragjur:read`.
  flows:
  - authorizationUrl: https://mcp.ragjur.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.ragjur.ai/oauth/token
  name: OAuth2
  source: openapi/ragjur-ai-openapi.json
scope_count: 1
scope_names:
- ragjur:read
scopes:
- description: Busca jurisprudencial e jurimetria (somente leitura)
  flows:
  - authorizationCode
  scope: ragjur:read
slug: ragjur-ai-scopes
source_filename: ragjur-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/ragjur-ai-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/ragjur-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.ragjur.ai/oauth/authorize\n    tokenUrl: https://mcp.ragjur.ai/oauth/token\n  description: OAuth 2.1 (PKCE S256, DCR RFC 7591, metadata RFC 8414/9728) do servidor MCP.\n    Escopo único `ragjur:read`.\nscopes:\n- scope: ragjur:read\n  description: Busca jurisprudencial e jurimetria (somente leitura)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/ragjur-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ragjur-ai/scopes/ragjur-ai-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Legal Tech
- Artificial Intelligence
- Search
- Brazil
- Jurimetria
token_bound: false
token_urls:
- https://mcp.ragjur.ai/oauth/token
---
