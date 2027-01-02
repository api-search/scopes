---
api_specs:
- filename: solidroad-assignments-api-openapi.yml
  format: yaml
  label: Solidroad Assignments API
  slug: solidroad-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-assignments-api-openapi.yml
- filename: solidroad-attempts-api-openapi.yml
  format: yaml
  label: Solidroad Attempts API
  slug: solidroad-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-attempts-api-openapi.yml
- filename: solidroad-deletions-api-openapi.yml
  format: yaml
  label: Solidroad Deletions API
  slug: solidroad-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-deletions-api-openapi.yml
- filename: solidroad-enrollments-api-openapi.yml
  format: yaml
  label: Solidroad Enrollments API
  slug: solidroad-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-enrollments-api-openapi.yml
- filename: solidroad-groups-api-openapi.yml
  format: yaml
  label: Solidroad Groups API
  slug: solidroad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-groups-api-openapi.yml
- filename: solidroad-people-api-openapi.yml
  format: yaml
  label: Solidroad People API
  slug: solidroad-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-people-api-openapi.yml
- filename: solidroad-scorecards-api-openapi.yml
  format: yaml
  label: Solidroad Scorecards API
  slug: solidroad-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-scorecards-api-openapi.yml
- filename: solidroad-simulations-api-openapi.yml
  format: yaml
  label: Solidroad Simulations API
  slug: solidroad-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-simulations-api-openapi.yml
- filename: solidroad-whoami-api-openapi.yml
  format: yaml
  label: Solidroad Whoami API
  slug: solidroad-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-whoami-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.solidroad.com/api-reference/v2/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Solidroad Scopes
name_suffix: OAuth Scopes
note: API-key scopes (not OAuth scopes) documented for version 2. Every key has these scopes today. The MCP resource advertises OAuth scopes openid, profile, email, offline_access via https://api.solidroad.com/.well-known/oauth-protected-resource.
oauth_evidence: true
overview: 'Solidroad publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Solidroad API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Solidroad
provider_slug: solidroad
schemes: []
scope_count: 10
scope_names:
- assignments:read
- attempts:read
- people:read
- groups:read
- scorecards:read
- simulations:read
- openid
- profile
- email
- offline_access
scopes:
- description: ''
  flows: []
  scope: assignments:read
- description: ''
  flows: []
  scope: attempts:read
- description: ''
  flows: []
  scope: people:read
- description: ''
  flows: []
  scope: groups:read
- description: ''
  flows: []
  scope: scorecards:read
- description: ''
  flows: []
  scope: simulations:read
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: solidroad-scopes
source_filename: solidroad-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.solidroad.com/api-reference/v2/authentication\ndocs: https://docs.solidroad.com/api-reference/v2/authentication\nnote: API-key scopes (not OAuth scopes) documented for version 2. Every key has these scopes today. The MCP resource\n  advertises OAuth scopes openid, profile, email, offline_access via https://api.solidroad.com/.well-known/oauth-protected-resource.\nscopes:\n- name: assignments:read\n  endpoints:\n  - GET /v2/assignments\n  - GET /v2/assignments/{id}\n  - GET /v2/assignments/{id}/enrollments\n  - GET /v2/enrollments\n- name: attempts:read\n  endpoints:\n  - GET /v2/attempts\n  - GET /v2/attempts/{id}\n  - GET /v2/attempts/{id}/transcript\n- name: people:read\n  endpoints:\n  - GET /v2/people\n  - GET /v2/people/{id}\n- name: groups:read\n  endpoints:\n  - GET /v2/groups\n  - GET /v2/groups/{id}\n  - GET /v2/groups/{id}/members\n  - GET /v2/groups/{id}/leads\n- name: scorecards:read\n  endpoints:\n\
  \  - GET /v2/scorecards\n  - GET /v2/scorecards/{id}\n  - GET /v2/scorecards/{id}/versions\n  - GET /v2/scorecards/{id}/versions/{versionId}\n- name: simulations:read\n  endpoints:\n  - GET /v2/simulations\n  - GET /v2/simulations/{id}\n  - GET /v2/simulations/{id}/versions\n- name: openid\n  kind: oauth\n  resource: https://api.solidroad.com/mcp\n- name: profile\n  kind: oauth\n  resource: https://api.solidroad.com/mcp\n- name: email\n  kind: oauth\n  resource: https://api.solidroad.com/mcp\n- name: offline_access\n  kind: oauth\n  resource: https://api.solidroad.com/mcp\n"
source_yaml_url: https://artifacts.apis.io/solidroad/scopes/solidroad-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Artificial Intelligence
- Customer Experience
- Customer Service
- Training
- Learning and Development
- Simulation
- Coaching
token_bound: false
token_urls: []
---
