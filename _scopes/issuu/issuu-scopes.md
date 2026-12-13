---
api_specs:
- filename: issuu-drafts-api-openapi.yml
  format: yaml
  label: Issuu Drafts API
  slug: issuu-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-drafts-api-openapi.yml
- filename: issuu-oauth-api-openapi.yml
  format: yaml
  label: Issuu OAuth API
  slug: issuu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-oauth-api-openapi.yml
- filename: issuu-publications-api-openapi.yml
  format: yaml
  label: Issuu Publications API
  slug: issuu-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-publications-api-openapi.yml
- filename: issuu-stacks-api-openapi.yml
  format: yaml
  label: Issuu Stacks API
  slug: issuu-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-stacks-api-openapi.yml
- filename: issuu-statistics-api-openapi.yml
  format: yaml
  label: Issuu Statistics API
  slug: issuu-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-statistics-api-openapi.yml
- filename: issuu-user-api-openapi.yml
  format: yaml
  label: Issuu User API
  slug: issuu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-user-api-openapi.yml
authorization_urls:
- https://oauth.issuu.com/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Issuu Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Issuu publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Issuu API on a user''s behalf.


  Tokens are issued from https://oauth.issuu.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Issuu
provider_slug: issuu
schemes:
- flows:
  - authorizationUrl: https://oauth.issuu.com/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth.issuu.com/oauth2/token
  name: oauth2
  source: openapi/issuu-openapi.json
- flows:
  - authorizationUrl: https://oauth.issuu.com/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth.issuu.com/oauth2/token
  name: oauth2
  source: openapi/issuu-openapi.yml
scope_count: 4
scope_names:
- document:read
- document:write
- offline
- openid
scopes:
- description: Read user documents
  flows:
  - authorizationCode
  scope: document:read
- description: Write user documents
  flows:
  - authorizationCode
  scope: document:write
- description: Offline
  flows:
  - authorizationCode
  scope: offline
- description: Get user profile
  flows:
  - authorizationCode
  scope: openid
slug: issuu-scopes
source_filename: issuu-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/issuu-openapi.json, openapi/issuu-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/issuu-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://oauth.issuu.com/oauth2/auth\n    tokenUrl: https://oauth.issuu.com/oauth2/token\n- name: oauth2\n  source: openapi/issuu-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://oauth.issuu.com/oauth2/auth\n    tokenUrl: https://oauth.issuu.com/oauth2/token\nscopes:\n- scope: document:read\n  description: Read user documents\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/issuu-openapi.json\n  - openapi/issuu-openapi.yml\n- scope: document:write\n  description: Write user documents\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/issuu-openapi.json\n  - openapi/issuu-openapi.yml\n- scope: offline\n  description: Offline\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/issuu-openapi.json\n\
  \  - openapi/issuu-openapi.yml\n- scope: openid\n  description: Get user profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/issuu-openapi.json\n  - openapi/issuu-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/issuu/scopes/issuu-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Publishing
- Digital Media
- Content Creation
- Marketing
- Education
- Company
token_bound: false
token_urls:
- https://oauth.issuu.com/oauth2/token
---
