---
api_specs:
- filename: usebrains-app-auth-api-openapi.yml
  format: yaml
  label: Brains Auth API
  slug: usebrains-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-auth-api-openapi.yml
- filename: usebrains-app-discovery-api-openapi.yml
  format: yaml
  label: Brains Discovery API
  slug: usebrains-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-discovery-api-openapi.yml
- filename: usebrains-app-health-api-openapi.yml
  format: yaml
  label: Brains Health API
  slug: usebrains-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-health-api-openapi.yml
- filename: usebrains-app-session-api-openapi.yml
  format: yaml
  label: Brains Session API
  slug: usebrains-app-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-session-api-openapi.yml
- filename: usebrains-app-tools-api-openapi.yml
  format: yaml
  label: Brains Tools API
  slug: usebrains-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-tools-api-openapi.yml
- filename: usebrains-app-wiki-api-openapi.yml
  format: yaml
  label: Brains Wiki API
  slug: usebrains-app-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-wiki-api-openapi.yml
authorization_urls:
- https://lets.usebrains.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Brains Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Brains publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Brains API on a user''s behalf.


  Tokens are issued from https://lets.usebrains.app/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Brains
provider_slug: usebrains-app
schemes:
- flows:
  - authorizationUrl: https://lets.usebrains.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://lets.usebrains.app/oauth/token
  name: OAuth2
  source: openapi/usebrains-app-openapi.json
scope_count: 2
scope_names:
- wiki.read
- wiki.write
scopes:
- description: Read wiki content and metadata
  flows:
  - authorizationCode
  scope: wiki.read
- description: Create, update, patch, and move wiki content
  flows:
  - authorizationCode
  scope: wiki.write
slug: usebrains-app-scopes
source_filename: usebrains-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/usebrains-app-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/usebrains-app-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://lets.usebrains.app/oauth/authorize\n    tokenUrl: https://lets.usebrains.app/oauth/token\nscopes:\n- scope: wiki.read\n  description: Read wiki content and metadata\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/usebrains-app-openapi.json\n- scope: wiki.write\n  description: Create, update, patch, and move wiki content\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/usebrains-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/usebrains-app/scopes/usebrains-app-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- AI Assistant
- Project Memory
- Data Export
token_bound: false
token_urls:
- https://lets.usebrains.app/oauth/token
---
