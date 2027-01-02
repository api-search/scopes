---
api_specs:
- filename: gency-ai-openapi-generated.yml
  format: yaml
  label: GENCY OpenAPI
  slug: gency-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gency-ai/openapi/_ae-authored/gency-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://developers.gency.ai/llm/guides/credentials.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GENCY Scopes
name_suffix: OAuth Scopes
note: scopes_supported in the live authorization-server metadata (HTTP 200, fetched 2026-12-24) lists the same five scopes.
oauth_evidence: true
overview: 'GENCY publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GENCY API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GENCY
provider_slug: gency-ai
schemes: []
scope_count: 5
scope_names:
- product:read
- product:write
- team:read
- team:write
- user:read
scopes:
- description: Read products (상품 조회)
  flows: []
  scope: product:read
- description: Create/update/delete products (상품 생성/수정/삭제)
  flows: []
  scope: product:write
- description: Read team information (팀 조회)
  flows: []
  scope: team:read
- description: Update/manage team (팀 수정/관리)
  flows: []
  scope: team:write
- description: Read users (사용자 조회)
  flows: []
  scope: user:read
slug: gency-ai-scopes
source_filename: gency-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: GENCY OAuth scopes

  generated: ''2026-12-24''

  method: searched

  source: https://developers.gency.ai/llm/api-reference/authentication.md

  docs: https://developers.gency.ai/llm/guides/credentials.md

  discovery: https://openapi.gency.ai/.well-known/oauth-authorization-server

  scopes:

  - {name: ''product:read'', description: Read products (상품 조회)}

  - {name: ''product:write'', description: Create/update/delete products (상품 생성/수정/삭제)}

  - {name: ''team:read'', description: Read team information (팀 조회)}

  - {name: ''team:write'', description: Update/manage team (팀 수정/관리)}

  - {name: ''user:read'', description: Read users (사용자 조회)}

  note: scopes_supported in the live authorization-server metadata (HTTP 200, fetched 2026-12-24) lists the same five scopes.

  '
source_yaml_url: https://artifacts.apis.io/gency-ai/scopes/gency-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Artificial Intelligence
- Image Generation
- E-Commerce
- Product Content
- Fashion
- MCP
- OAuth
- Webhook
- South Korea
token_bound: false
token_urls: []
---
