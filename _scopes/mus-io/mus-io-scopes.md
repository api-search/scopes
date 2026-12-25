---
api_specs:
- filename: mus-io-guide-api-openapi.yml
  format: yaml
  label: MUS.IO Guide API
  slug: mus-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-guide-api-openapi.yml
- filename: mus-io-instruments-api-openapi.yml
  format: yaml
  label: MUS.IO Instruments API
  slug: mus-io-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-instruments-api-openapi.yml
- filename: mus-io-jobs-api-openapi.yml
  format: yaml
  label: MUS.IO Jobs API
  slug: mus-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-jobs-api-openapi.yml
- filename: mus-io-oauth-api-openapi.yml
  format: yaml
  label: MUS.IO OAuth API
  slug: mus-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-oauth-api-openapi.yml
- filename: mus-io-status-api-openapi.yml
  format: yaml
  label: MUS.IO Status API
  slug: mus-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-status-api-openapi.yml
- filename: mus-io-usage-api-openapi.yml
  format: yaml
  label: MUS.IO Usage API
  slug: mus-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-usage-api-openapi.yml
authorization_urls:
- https://mus.io/oauth/authorize
description: ''
docs: https://mus.io/agents.md#3-sign-in-with-a-device-code-no-mcp
flows:
- authorizationCode
- x-deviceAuthorization
kind: oauth-scopes
layout: scope
method: searched
name: MUS.IO Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'MUS.IO publishes 1 OAuth 2.0 scope via the authorizationCode and x-deviceAuthorization flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the MUS.IO API on a user''s behalf.


  Tokens are issued from https://mus.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MUS.IO
provider_slug: mus-io
schemes:
- description: Sign in as the person, render scope only. Agents without a browser use the device code (x-deviceAuthorization; client_id musio-device, no registration). MCP clients discover all of it from https://mus.io/.well-known/oauth-authorization-server.
  flows:
  - authorizationUrl: https://mus.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://mus.io/oauth/token
  - flow: x-deviceAuthorization
    tokenUrl: https://mus.io/oauth/token
  name: musioOAuth
  source: openapi/mus-io-openapi.yml
scope_count: 1
scope_names:
- render
scopes:
- description: 'Make music with your mus.io instruments: search instruments, read their cards, render audio and scores, and read the jobs this connection made.'
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: render
slug: mus-io-scopes
source_filename: mus-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mus.io/agents.md\nschemes:\n- name: musioOAuth\n  source: openapi/mus-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mus.io/oauth/authorize\n    tokenUrl: https://mus.io/oauth/token\n  - flow: x-deviceAuthorization\n    tokenUrl: https://mus.io/oauth/token\n  description: Sign in as the person, render scope only. Agents without a browser use the device code\n    (x-deviceAuthorization; client_id musio-device, no registration). MCP clients discover all of it from\n    https://mus.io/.well-known/oauth-authorization-server.\nscopes:\n- scope: render\n  description: 'Make music with your mus.io instruments: search instruments, read their cards, render\n    audio and scores, and read the jobs this connection made.'\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/mus-io-openapi.yml\n  limits: Tokens and keys only render. They cannot manage keys or\
  \ the account. (reason `scope`, HTTP 403)\ndocs: https://mus.io/agents.md#3-sign-in-with-a-device-code-no-mcp\n"
source_yaml_url: https://artifacts.apis.io/mus-io/scopes/mus-io-scopes.yml
summary_line: 1 scope · authorizationCode/x-deviceAuthorization
tags:
- Company
- Music
- Audio
- Sampled Instruments
- Music Notation
- AI Agents
- MCP
- Rendering
token_bound: false
token_urls:
- https://mus.io/oauth/token
---
