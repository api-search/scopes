---
api_specs:
- filename: taskaid-ai-account-api-openapi.yml
  format: yaml
  label: Taskaid Account API
  slug: taskaid-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-account-api-openapi.yml
- filename: taskaid-ai-lists-api-openapi.yml
  format: yaml
  label: Taskaid Lists API
  slug: taskaid-ai-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-lists-api-openapi.yml
- filename: taskaid-ai-plans-api-openapi.yml
  format: yaml
  label: Taskaid Plans API
  slug: taskaid-ai-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-plans-api-openapi.yml
- filename: taskaid-ai-tasks-api-openapi.yml
  format: yaml
  label: Taskaid Tasks API
  slug: taskaid-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-tasks-api-openapi.yml
authorization_urls:
- /oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Taskaid Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Taskaid publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Taskaid API on a user''s behalf.


  Tokens are issued from /oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Taskaid
provider_slug: taskaid-ai
schemes:
- flows:
  - authorizationUrl: /oauth/authorize
    flow: authorizationCode
    tokenUrl: /oauth/token
  name: oauth2
  source: openapi/dev-taskaid-ai-openapi.json
- flows:
  - authorizationUrl: /oauth/authorize
    flow: authorizationCode
    tokenUrl: /oauth/token
  name: oauth2
  source: openapi/taskaid-ai-openapi.json
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Read
  flows:
  - authorizationCode
  scope: read
- description: Write
  flows:
  - authorizationCode
  scope: write
slug: taskaid-ai-scopes
source_filename: taskaid-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/dev-taskaid-ai-openapi.json, openapi/taskaid-ai-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/dev-taskaid-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /oauth/authorize\n    tokenUrl: /oauth/token\n- name: oauth2\n  source: openapi/taskaid-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /oauth/authorize\n    tokenUrl: /oauth/token\nscopes:\n- scope: read\n  description: Read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dev-taskaid-ai-openapi.json\n  - openapi/taskaid-ai-openapi.json\n- scope: write\n  description: Write\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dev-taskaid-ai-openapi.json\n  - openapi/taskaid-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/taskaid-ai/scopes/taskaid-ai-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- Artificial Intelligence
- Task Management
- Automation
- Productivity
token_bound: false
token_urls:
- /oauth/token
---
