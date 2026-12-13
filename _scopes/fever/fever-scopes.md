---
api_specs:
- filename: fever-authentication-api-openapi.yml
  format: yaml
  label: Fever Authentication API
  slug: fever-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fever/openapi/fever-authentication-api-openapi.yml
- filename: fever-feverzone-api-openapi.yml
  format: yaml
  label: Fever FeverZone API
  slug: fever-feverzone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fever/openapi/fever-feverzone-api-openapi.yml
- filename: fever-order-items-api-openapi.yml
  format: yaml
  label: Fever Order Items API
  slug: fever-order-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fever/openapi/fever-order-items-api-openapi.yml
- filename: fever-plans-api-openapi.yml
  format: yaml
  label: Fever Plans API
  slug: fever-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fever/openapi/fever-plans-api-openapi.yml
- filename: fever-sessions-api-openapi.yml
  format: yaml
  label: Fever Sessions API
  slug: fever-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fever/openapi/fever-sessions-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- password
kind: oauth-scopes
layout: scope
method: none
name: Fever Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Fever uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from /v1/auth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fever
provider_slug: fever
schemes:
- flows:
  - flow: password
    tokenUrl: /v1/auth/token
  name: OAuth2PasswordBearer
  source: openapi/fever-authentication-api-openapi.yml
- flows:
  - flow: password
    tokenUrl: /v1/auth/token
  name: OAuth2PasswordBearer
  source: openapi/fever-feverzone-api-openapi.yml
- flows:
  - flow: password
    tokenUrl: /v1/auth/token
  name: OAuth2PasswordBearer
  source: openapi/fever-openapi.json
- flows:
  - flow: password
    tokenUrl: /v1/auth/token
  name: OAuth2PasswordBearer
  source: openapi/fever-order-items-api-openapi.yml
- flows:
  - flow: password
    tokenUrl: /v1/auth/token
  name: OAuth2PasswordBearer
  source: openapi/fever-plans-api-openapi.yml
- flows:
  - flow: password
    tokenUrl: /v1/auth/token
  name: OAuth2PasswordBearer
  source: openapi/fever-sessions-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: fever-scopes
source_filename: fever-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: none\nsource: openapi/fever-authentication-api-openapi.yml, openapi/fever-feverzone-api-openapi.yml,\n  openapi/fever-openapi.json, openapi/fever-order-items-api-openapi.yml, openapi/fever-plans-api-openapi.yml,\n  openapi/fever-sessions-api-openapi.yml\nschemes:\n- name: OAuth2PasswordBearer\n  source: openapi/fever-authentication-api-openapi.yml\n  flows:\n  - flow: password\n    tokenUrl: /v1/auth/token\n- name: OAuth2PasswordBearer\n  source: openapi/fever-feverzone-api-openapi.yml\n  flows:\n  - flow: password\n    tokenUrl: /v1/auth/token\n- name: OAuth2PasswordBearer\n  source: openapi/fever-openapi.json\n  flows:\n  - flow: password\n    tokenUrl: /v1/auth/token\n- name: OAuth2PasswordBearer\n  source: openapi/fever-order-items-api-openapi.yml\n  flows:\n  - flow: password\n    tokenUrl: /v1/auth/token\n- name: OAuth2PasswordBearer\n  source: openapi/fever-plans-api-openapi.yml\n  flows:\n  - flow: password\n    tokenUrl: /v1/auth/token\n\
  - name: OAuth2PasswordBearer\n  source: openapi/fever-sessions-api-openapi.yml\n  flows:\n  - flow: password\n    tokenUrl: /v1/auth/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/fever/scopes/fever-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Consumer
- Live Entertainment
- Event
- Ticketing
- Experience
- Reporting
- MCP
token_bound: false
token_urls:
- /v1/auth/token
---
