---
api_specs:
- filename: huodouai-com-a2a-api-openapi.yml
  format: yaml
  label: Huodouai Hub A2A标准 API
  slug: huodouai-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-a2a-api-openapi.yml
- filename: huodouai-com-api-api-openapi.yml
  format: yaml
  label: Huodouai Hub 中枢真值API API
  slug: huodouai-com-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-api-api-openapi.yml
- filename: huodouai-com-default-api-openapi.yml
  format: yaml
  label: Huodouai Hub 审核管理 API
  slug: huodouai-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-default-api-openapi.yml
- filename: huodouai-com-oauth-oidc-api-openapi.yml
  format: yaml
  label: Huodouai Hub O Auth/OIDC API
  slug: huodouai-com-oauth-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-oauth-oidc-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Huodouai Hub Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Huodouai Hub uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from /v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Huodouai Hub
provider_slug: huodouai-com
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: /v1/oauth/token
  name: OAuth2
  source: openapi/huodouai-com-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: huodouai-com-scopes
source_filename: huodouai-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: none\nsource: openapi/huodouai-com-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/huodouai-com-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /v1/oauth/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/huodouai-com/scopes/huodouai-com-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- AIOS
- MCP
- Compute
token_bound: false
token_urls:
- /v1/oauth/token
---
