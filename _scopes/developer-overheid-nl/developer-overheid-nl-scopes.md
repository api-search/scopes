---
api_specs:
- filename: don-schema-register-openapi.json
  format: json
  label: Schema-register API
  slug: schema-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developer-overheid-nl/openapi/don-schema-register-openapi.json
- filename: don-tools-api-openapi.yaml
  format: yaml
  label: Tools API
  slug: tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developer-overheid-nl/openapi/don-tools-api-openapi.yaml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Dutch Government API Register Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Dutch Government API Register publishes 7 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dutch Government API Register API on a user''s behalf.


  Tokens are issued from https://auth.developer.overheid.nl/realms/don/protocol/openid-connect/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dutch Government API Register
provider_slug: developer-overheid-nl
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://auth.developer.overheid.nl/realms/don/protocol/openid-connect/token
  name: clientCredentials
  source: openapi/don-schema-register-openapi.json
- flows:
  - flow: clientCredentials
    tokenUrl: https://auth.developer.overheid.nl/realms/don/protocol/openid-connect/token
  name: clientCredentials
  source: openapi/don-tools-api-openapi.yaml
scope_count: 7
scope_names:
- events:read
- events:write
- organisations:read
- organisations:write
- schemas:read
- schemas:write
- tools
scopes:
- description: Read events
  flows:
  - clientCredentials
  scope: events:read
- description: Create, change and delete events
  flows:
  - clientCredentials
  scope: events:write
- description: Read access to organisations
  flows:
  - clientCredentials
  scope: organisations:read
- description: Write access to organisations
  flows:
  - clientCredentials
  scope: organisations:write
- description: Read access to schemas
  flows:
  - clientCredentials
  scope: schemas:read
- description: Write access to schemas
  flows:
  - clientCredentials
  scope: schemas:write
- description: Access to tools endpoints
  flows:
  - clientCredentials
  scope: tools
slug: developer-overheid-nl-scopes
source_filename: developer-overheid-nl-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/don-schema-register-openapi.json, openapi/don-tools-api-openapi.yaml\nschemes:\n- name: clientCredentials\n  source: openapi/don-schema-register-openapi.json\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.developer.overheid.nl/realms/don/protocol/openid-connect/token\n- name: clientCredentials\n  source: openapi/don-tools-api-openapi.yaml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.developer.overheid.nl/realms/don/protocol/openid-connect/token\nscopes:\n- scope: events:read\n  description: Read events\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/don-tools-api-openapi.yaml\n- scope: events:write\n  description: Create, change and delete events\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/don-tools-api-openapi.yaml\n- scope: organisations:read\n  description: Read access to organisations\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/don-schema-register-openapi.json\n\
  - scope: organisations:write\n  description: Write access to organisations\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/don-schema-register-openapi.json\n- scope: schemas:read\n  description: Read access to schemas\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/don-schema-register-openapi.json\n- scope: schemas:write\n  description: Write access to schemas\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/don-schema-register-openapi.json\n- scope: tools\n  description: Access to tools endpoints\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/don-tools-api-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/developer-overheid-nl/scopes/developer-overheid-nl-scopes.yml
summary_line: 7 scopes · clientCredentials
tags:
- Government
- Netherlands
- Open Data
- Transparency
token_bound: false
token_urls:
- https://auth.developer.overheid.nl/realms/don/protocol/openid-connect/token
---
