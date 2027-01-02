---
api_specs:
- filename: paradedb-openapi-json-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud API - Specification
  slug: paradedb-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-openapi-json-api-openapi.yml
- filename: paradedb-openapi-yaml-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud API - Specification (YAML)
  slug: paradedb-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-openapi-yaml-api-openapi.yml
- filename: paradedb-organizations-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud Organizations API
  slug: paradedb-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-organizations-api-openapi.yml
- filename: paradedb-whoami-api-openapi.yml
  format: yaml
  label: ParadeDB Cloud Whoami API
  slug: paradedb-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradedb/openapi/paradedb-whoami-api-openapi.yml
authorization_urls:
- https://auth.paradedb.com/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: ParadeDB Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'ParadeDB uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://auth.paradedb.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ParadeDB
provider_slug: paradedb
schemes:
- description: 'Request the API origin as the OAuth resource, without a trailing slash.

    Public clients must use PKCE. No custom scopes are required.'
  flows:
  - authorizationUrl: https://auth.paradedb.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://auth.paradedb.com/oauth2/token
  name: oauth2
  source: openapi/paradedb-openapi-json-api-openapi.yml
- description: 'Request the API origin as the OAuth resource, without a trailing slash.

    Public clients must use PKCE. No custom scopes are required.'
  flows:
  - authorizationUrl: https://auth.paradedb.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://auth.paradedb.com/oauth2/token
  name: oauth2
  source: openapi/paradedb-openapi-yaml-api-openapi.yml
- description: 'Request the API origin as the OAuth resource, without a trailing slash.

    Public clients must use PKCE. No custom scopes are required.'
  flows:
  - authorizationUrl: https://auth.paradedb.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://auth.paradedb.com/oauth2/token
  name: oauth2
  source: openapi/paradedb-organizations-api-openapi.yml
- description: 'Request the API origin as the OAuth resource, without a trailing slash.

    Public clients must use PKCE. No custom scopes are required.'
  flows:
  - authorizationUrl: https://auth.paradedb.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://auth.paradedb.com/oauth2/token
  name: oauth2
  source: openapi/paradedb-whoami-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: paradedb-scopes
source_filename: paradedb-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/paradedb-openapi-json-api-openapi.yml, openapi/paradedb-openapi-yaml-api-openapi.yml,\n  openapi/paradedb-organizations-api-openapi.yml, openapi/paradedb-whoami-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/paradedb-openapi-json-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.paradedb.com/oauth2/authorize\n    tokenUrl: https://auth.paradedb.com/oauth2/token\n  description: |-\n    Request the API origin as the OAuth resource, without a trailing slash.\n    Public clients must use PKCE. No custom scopes are required.\n- name: oauth2\n  source: openapi/paradedb-openapi-yaml-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.paradedb.com/oauth2/authorize\n    tokenUrl: https://auth.paradedb.com/oauth2/token\n  description: |-\n    Request the API origin as the OAuth resource, without a trailing slash.\n    Public clients must\
  \ use PKCE. No custom scopes are required.\n- name: oauth2\n  source: openapi/paradedb-organizations-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.paradedb.com/oauth2/authorize\n    tokenUrl: https://auth.paradedb.com/oauth2/token\n  description: |-\n    Request the API origin as the OAuth resource, without a trailing slash.\n    Public clients must use PKCE. No custom scopes are required.\n- name: oauth2\n  source: openapi/paradedb-whoami-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.paradedb.com/oauth2/authorize\n    tokenUrl: https://auth.paradedb.com/oauth2/token\n  description: |-\n    Request the API origin as the OAuth resource, without a trailing slash.\n    Public clients must use PKCE. No custom scopes are required.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/paradedb/scopes/paradedb-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Search
- Full-Text Search
- Vector Search
- Analytics
- PostgreSQL
- Database
- Elasticsearch Alternative
- Cloud
token_bound: false
token_urls:
- https://auth.paradedb.com/oauth2/token
---
