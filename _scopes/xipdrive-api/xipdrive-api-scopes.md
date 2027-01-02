---
api_specs:
- filename: xipdrive-api-openapi.yml
  format: yaml
  label: XipDrive API
  slug: xipdrive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipdrive-api/openapi/xipdrive-api-openapi.yml
authorization_urls:
- https://backend.xipdrive.com/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: XipDrive Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'XipDrive publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the XipDrive API on a user''s behalf.


  Tokens are issued from https://backend.xipdrive.com/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: XipDrive
provider_slug: xipdrive-api
schemes:
- flows:
  - authorizationUrl: https://backend.xipdrive.com/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://backend.xipdrive.com/auth/oauth2/token
  name: oauth2
  source: openapi/xipdrive-api-openapi.yml
scope_count: 2
scope_names:
- files
- pins
scopes:
- description: ''
  flows:
  - authorizationCode
  scope: files
- description: ''
  flows:
  - authorizationCode
  scope: pins
slug: xipdrive-api-scopes
source_filename: xipdrive-api-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/xipdrive-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/xipdrive-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://backend.xipdrive.com/auth/oauth2/authorize\n    tokenUrl: https://backend.xipdrive.com/auth/oauth2/token\nscopes:\n- scope: files\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xipdrive-api-openapi.yml\n- scope: pins\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xipdrive-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/xipdrive-api/scopes/xipdrive-api-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- File
- File Storage
- IPFS
- Audit
- MCP
token_bound: false
token_urls:
- https://backend.xipdrive.com/auth/oauth2/token
---
