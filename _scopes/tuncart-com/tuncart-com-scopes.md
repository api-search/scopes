---
api_specs:
- filename: tuncart-com-files-api-openapi.yml
  format: yaml
  label: Tunc Art Files API
  slug: tuncart-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncart-com/openapi/tuncart-com-files-api-openapi.yml
- filename: tuncart-com-storage-api-openapi.yml
  format: yaml
  label: Tunc Art Storage API
  slug: tuncart-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncart-com/openapi/tuncart-com-storage-api-openapi.yml
authorization_urls:
- https://core.tunc.ai/oauth/authorize
description: ''
docs: https://tuncart.com/auth.md
flows:
- authorizationCode
- deviceAuthorization
kind: oauth-scopes
layout: scope
method: searched
name: Tunc Art Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tunc Art publishes 5 OAuth 2.0 scopes via the authorizationCode and deviceAuthorization flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tunc Art API on a user''s behalf.


  Tokens are issued from https://core.tunc.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tunc Art
provider_slug: tuncart-com
schemes:
- description: Sign in with Tunc (OAuth 2.1 with PKCE, or the device flow).
  flows:
  - authorizationUrl: https://core.tunc.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://core.tunc.ai/oauth/token
  - flow: deviceAuthorization
    tokenUrl: https://core.tunc.ai/oauth/token
  name: oauth
  source: openapi/tuncart-com-openapi.yml
scope_count: 5
scope_names:
- art.delete
- art.publish
- art.read
- art.write
- orb.read
scopes:
- description: Delete files
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: art.delete
- description: Make files public
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: art.publish
- description: Open files
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: art.read
- description: Save files
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: art.write
- description: Read Tunc Orb
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: orb.read
slug: tuncart-com-scopes
source_filename: tuncart-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://tuncart.com/auth.md\nschemes:\n- name: oauth\n  source: openapi/tuncart-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://core.tunc.ai/oauth/authorize\n    tokenUrl: https://core.tunc.ai/oauth/token\n  - flow: deviceAuthorization\n    tokenUrl: https://core.tunc.ai/oauth/token\n  description: Sign in with Tunc (OAuth 2.1 with PKCE, or the device flow).\nscopes:\n- scope: art.delete\n  description: Delete files\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/tuncart-com-openapi.yml\n- scope: art.publish\n  description: Make files public\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/tuncart-com-openapi.yml\n- scope: art.read\n  description: Open files\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/tuncart-com-openapi.yml\n- scope: art.write\n  description: Save files\n  flows:\n\
  \  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/tuncart-com-openapi.yml\n- scope: orb.read\n  description: Read Tunc Orb\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/tuncart-com-openapi.yml\ndocs: https://tuncart.com/auth.md\nscopes_supported_prm:\n  url: https://tuncart.com/.well-known/oauth-protected-resource\n  scopes:\n  - orb.read\n  - art.read\n  - art.write\n  - art.delete\n  - art.publish\n"
source_yaml_url: https://artifacts.apis.io/tuncart-com/scopes/tuncart-com-scopes.yml
summary_line: 5 scopes · authorizationCode/deviceAuthorization
tags:
- Company
- File Sharing
- File Storage
- AI Agents
- MCP
- A2A
- Artificial Intelligence
token_bound: false
token_urls:
- https://core.tunc.ai/oauth/token
---
