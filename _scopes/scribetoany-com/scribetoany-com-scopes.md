---
api_specs:
- filename: scribetoany-com-files-api-openapi.yml
  format: yaml
  label: ScribeToAny Files API
  slug: scribetoany-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-files-api-openapi.yml
- filename: scribetoany-com-me-api-openapi.yml
  format: yaml
  label: ScribeToAny Me API
  slug: scribetoany-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-me-api-openapi.yml
- filename: scribetoany-com-transcriptions-api-openapi.yml
  format: yaml
  label: ScribeToAny Transcriptions API
  slug: scribetoany-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-transcriptions-api-openapi.yml
- filename: scribetoany-com-usage-api-openapi.yml
  format: yaml
  label: ScribeToAny Usage API
  slug: scribetoany-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-usage-api-openapi.yml
authorization_urls:
- https://scribetoany.com/api/auth/mcp/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: ScribeToAny Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ScribeToAny publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the ScribeToAny API on a user''s behalf.


  Tokens are issued from https://scribetoany.com/api/auth/mcp/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ScribeToAny
provider_slug: scribetoany-com
schemes:
- description: Authorization code with PKCE (S256). Register a client at https://scribetoany.com/api/auth/mcp/register (RFC 7591). Request offline_access for a refresh token.
  flows:
  - authorizationUrl: https://scribetoany.com/api/auth/mcp/authorize
    flow: authorizationCode
    tokenUrl: https://scribetoany.com/api/auth/mcp/token
  name: oauth2
  source: openapi/scribetoany-com-openapi.json
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: Account email
  flows:
  - authorizationCode
  scope: email
- description: Refresh token
  flows:
  - authorizationCode
  scope: offline_access
- description: Identify the account
  flows:
  - authorizationCode
  scope: openid
- description: Account name
  flows:
  - authorizationCode
  scope: profile
slug: scribetoany-com-scopes
source_filename: scribetoany-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/scribetoany-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/scribetoany-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://scribetoany.com/api/auth/mcp/authorize\n    tokenUrl: https://scribetoany.com/api/auth/mcp/token\n  description: Authorization code with PKCE (S256). Register a client at https://scribetoany.com/api/auth/mcp/register\n    (RFC 7591). Request offline_access for a refresh token.\nscopes:\n- scope: email\n  description: Account email\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scribetoany-com-openapi.json\n- scope: offline_access\n  description: Refresh token\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scribetoany-com-openapi.json\n- scope: openid\n  description: Identify the account\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scribetoany-com-openapi.json\n- scope: profile\n  description: Account name\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/scribetoany-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scribetoany-com/scopes/scribetoany-com-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- Artificial Intelligence
- Transcription
- Translation
- Audio
token_bound: false
token_urls:
- https://scribetoany.com/api/auth/mcp/token
---
