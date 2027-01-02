---
api_specs:
- filename: area21-io-decisions-api-openapi.yml
  format: yaml
  label: Area21 Decisions API
  slug: area21-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-decisions-api-openapi.yml
- filename: area21-io-embeddings-api-openapi.yml
  format: yaml
  label: Area21 Embeddings API
  slug: area21-io-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-embeddings-api-openapi.yml
- filename: area21-io-models-api-openapi.yml
  format: yaml
  label: Area21 Models API
  slug: area21-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-models-api-openapi.yml
- filename: area21-io-moderations-api-openapi.yml
  format: yaml
  label: Area21 Moderations API
  slug: area21-io-moderations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-moderations-api-openapi.yml
- filename: area21-io-provider-api-openapi.yml
  format: yaml
  label: Area21 Provider API
  slug: area21-io-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-provider-api-openapi.yml
- filename: area21-io-systemone-api-openapi.yml
  format: yaml
  label: Area21 Systemone API
  slug: area21-io-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-systemone-api-openapi.yml
- filename: area21-io-chat-completions-api-openapi.yml
  format: yaml
  label: Area21 Chat Completions API
  slug: area21-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area21-io/openapi/area21-io-chat-completions-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Area21 Scopes
name_suffix: OAuth Scopes
note: Scope names as advertised in the protected-resource metadata; the provider publishes no descriptions. The README states the server needs no authentication.
oauth_evidence: true
overview: 'Area21 publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Area21 API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Area21
provider_slug: area21-io
schemes: []
scope_count: 3
scope_names:
- worth:lookup
- worth:pro
- offline_access
scopes:
- description: ''
  flows: []
  scope: worth:lookup
- description: ''
  flows: []
  scope: worth:pro
- description: Refresh-token access (standard OIDC scope).
  flows: []
  scope: offline_access
slug: area21-io-scopes
source_filename: area21-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://worth.area21.io/.well-known/oauth-protected-resource\napi: Worth MCP Server\nresource: https://worth.area21.io/mcp\nauthorization_servers:\n- https://worth.area21.io\nscopes:\n- name: worth:lookup\n  description: null\n- name: worth:pro\n  description: null\n- name: offline_access\n  description: Refresh-token access (standard OIDC scope).\nnote: Scope names as advertised in the protected-resource metadata; the provider publishes no descriptions. The README states the server needs no authentication.\n"
source_yaml_url: https://artifacts.apis.io/area21-io/scopes/area21-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- Inference
- Embeddings
- MCP
- x402
- Pricing
- Product Studio
token_bound: false
token_urls: []
---
