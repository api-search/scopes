---
api_specs:
- filename: useaxis-dev-account-api-openapi.yml
  format: yaml
  label: Axis Account API
  slug: useaxis-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-account-api-openapi.yml
- filename: useaxis-dev-jobs-api-openapi.yml
  format: yaml
  label: Axis Jobs API
  slug: useaxis-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-jobs-api-openapi.yml
- filename: useaxis-dev-locks-api-openapi.yml
  format: yaml
  label: Axis Locks API
  slug: useaxis-dev-locks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-locks-api-openapi.yml
- filename: useaxis-dev-mcp-api-openapi.yml
  format: yaml
  label: Axis MCP API
  slug: useaxis-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-mcp-api-openapi.yml
- filename: useaxis-dev-search-api-openapi.yml
  format: yaml
  label: Axis Search API
  slug: useaxis-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-search-api-openapi.yml
- filename: useaxis-dev-team-api-openapi.yml
  format: yaml
  label: Axis Team API
  slug: useaxis-dev-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-team-api-openapi.yml
authorization_urls:
- https://useaxis.dev/api/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Axis Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Axis uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://useaxis.dev/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Axis
provider_slug: useaxis-dev
schemes:
- description: 'OAuth for MCP clients. Discovery: https://useaxis.dev/.well-known/oauth-authorization-server. Dynamic client registration is supported.'
  flows:
  - authorizationUrl: https://useaxis.dev/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://useaxis.dev/api/oauth/token
  name: OAuth2
  source: openapi/useaxis-dev-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: useaxis-dev-scopes
source_filename: useaxis-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: none\nsource: openapi/useaxis-dev-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/useaxis-dev-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://useaxis.dev/api/oauth/authorize\n    tokenUrl: https://useaxis.dev/api/oauth/token\n  description: 'OAuth for MCP clients. Discovery: https://useaxis.dev/.well-known/oauth-authorization-server.\n    Dynamic client registration is supported.'\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/useaxis-dev/scopes/useaxis-dev-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Coordination
- Multi-Agent
- Code Search
- Open Source
token_bound: false
token_urls:
- https://useaxis.dev/api/oauth/token
---
