---
api_specs:
- filename: echowave-io-account-api-openapi.yml
  format: yaml
  label: EchoWave Account API
  slug: echowave-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-account-api-openapi.yml
- filename: echowave-io-clips-api-openapi.yml
  format: yaml
  label: EchoWave Clips API
  slug: echowave-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-clips-api-openapi.yml
- filename: echowave-io-media-api-openapi.yml
  format: yaml
  label: EchoWave Media API
  slug: echowave-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-media-api-openapi.yml
- filename: echowave-io-projects-api-openapi.yml
  format: yaml
  label: EchoWave Projects API
  slug: echowave-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-projects-api-openapi.yml
- filename: echowave-io-renders-api-openapi.yml
  format: yaml
  label: EchoWave Renders API
  slug: echowave-io-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-renders-api-openapi.yml
- filename: echowave-io-segments-api-openapi.yml
  format: yaml
  label: EchoWave Segments API
  slug: echowave-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-segments-api-openapi.yml
- filename: echowave-io-status-api-openapi.yml
  format: yaml
  label: EchoWave Status API
  slug: echowave-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-status-api-openapi.yml
- filename: echowave-io-stock-api-openapi.yml
  format: yaml
  label: EchoWave Stock API
  slug: echowave-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-stock-api-openapi.yml
- filename: echowave-io-subtitles-api-openapi.yml
  format: yaml
  label: EchoWave Subtitles API
  slug: echowave-io-subtitles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-subtitles-api-openapi.yml
- filename: echowave-io-templates-api-openapi.yml
  format: yaml
  label: EchoWave Templates API
  slug: echowave-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-templates-api-openapi.yml
- filename: echowave-io-tools-api-openapi.yml
  format: yaml
  label: EchoWave Tools API
  slug: echowave-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-tools-api-openapi.yml
- filename: echowave-io-voices-api-openapi.yml
  format: yaml
  label: EchoWave Voices API
  slug: echowave-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-voices-api-openapi.yml
authorization_urls:
- https://echowave.io/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: EchoWave Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'EchoWave publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the EchoWave API on a user''s behalf.


  Tokens are issued from https://echowave.io/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EchoWave
provider_slug: echowave-io
schemes:
- flows:
  - authorizationUrl: https://echowave.io/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://echowave.io/api/auth/oauth2/token
  name: OAuth2
  source: openapi/echowave-io-openapi.yml
scope_count: 2
scope_names:
- api:read
- api:write
scopes:
- description: Read EchoWave resources.
  flows:
  - authorizationCode
  scope: api:read
- description: Create, edit and render EchoWave resources.
  flows:
  - authorizationCode
  scope: api:write
slug: echowave-io-scopes
source_filename: echowave-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/echowave-io-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/echowave-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://echowave.io/api/auth/oauth2/authorize\n    tokenUrl: https://echowave.io/api/auth/oauth2/token\nscopes:\n- scope: api:read\n  description: Read EchoWave resources.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/echowave-io-openapi.yml\n- scope: api:write\n  description: Create, edit and render EchoWave resources.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/echowave-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/echowave-io/scopes/echowave-io-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- Video Editing
- Video Rendering
- Audio
- Subtitles
- Text-to-Speech
- MCP
- AI Video
token_bound: false
token_urls:
- https://echowave.io/api/auth/oauth2/token
---
