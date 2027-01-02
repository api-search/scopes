---
api_specs:
- filename: datanika-io-catalog-api-openapi.yml
  format: yaml
  label: Datanika Catalog API
  slug: datanika-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-catalog-api-openapi.yml
- filename: datanika-io-connections-api-openapi.yml
  format: yaml
  label: Datanika Connections API
  slug: datanika-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-connections-api-openapi.yml
- filename: datanika-io-import-api-openapi.yml
  format: yaml
  label: Datanika Import API
  slug: datanika-io-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-import-api-openapi.yml
- filename: datanika-io-notifications-api-openapi.yml
  format: yaml
  label: Datanika Notifications API
  slug: datanika-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-notifications-api-openapi.yml
- filename: datanika-io-pipelines-api-openapi.yml
  format: yaml
  label: Datanika Pipelines API
  slug: datanika-io-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-pipelines-api-openapi.yml
- filename: datanika-io-runs-api-openapi.yml
  format: yaml
  label: Datanika Runs API
  slug: datanika-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-runs-api-openapi.yml
- filename: datanika-io-schedules-api-openapi.yml
  format: yaml
  label: Datanika Schedules API
  slug: datanika-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-schedules-api-openapi.yml
- filename: datanika-io-transformations-api-openapi.yml
  format: yaml
  label: Datanika Transformations API
  slug: datanika-io-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-transformations-api-openapi.yml
- filename: datanika-io-uploads-api-openapi.yml
  format: yaml
  label: Datanika Uploads API
  slug: datanika-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-uploads-api-openapi.yml
authorization_urls: []
description: ''
docs: https://datanika.io/api/reference/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Datanika Scopes
name_suffix: OAuth Scopes
note: Scopes from the live authorization server metadata (scopes_supported). The same scopes bound REST API keys ("Keys with no scopes have full access"). The API Reference scope table uses singular names (connection:read, run:execute, import) while the trigger examples and the authorization server use plural names (pipelines:write, runs:write) - recorded as a documentation inconsistency. A client that asks for no recognised scope gets the eight *:read scopes.
oauth_evidence: true
overview: 'Datanika publishes 15 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Datanika API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Datanika
provider_slug: datanika-io
schemes: []
scope_count: 15
scope_names:
- catalog:read
- connections:read
- notifications:read
- pipelines:read
- runs:read
- schedules:read
- transformations:read
- uploads:read
- connections:write
- notifications:write
- pipelines:write
- runs:write
- schedules:write
- transformations:write
- uploads:write
scopes:
- description: Read catalog
  flows: []
  scope: catalog:read
- description: Read connections
  flows: []
  scope: connections:read
- description: Read notifications
  flows: []
  scope: notifications:read
- description: Read pipelines
  flows: []
  scope: pipelines:read
- description: Read runs
  flows: []
  scope: runs:read
- description: Read schedules
  flows: []
  scope: schedules:read
- description: Read transformations
  flows: []
  scope: transformations:read
- description: Read uploads
  flows: []
  scope: uploads:read
- description: Create, modify, delete connections
  flows: []
  scope: connections:write
- description: Create, modify, delete notifications
  flows: []
  scope: notifications:write
- description: Create, modify, delete pipelines and trigger runs
  flows: []
  scope: pipelines:write
- description: Create, modify, delete runs; cancel runs
  flows: []
  scope: runs:write
- description: Create, modify, delete schedules
  flows: []
  scope: schedules:write
- description: Create, modify, delete transformations and trigger runs
  flows: []
  scope: transformations:write
- description: Create, modify, delete uploads and trigger runs
  flows: []
  scope: uploads:write
slug: datanika-io-scopes
source_filename: datanika-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Datanika OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.datanika.io/.well-known/oauth-authorization-server\n- https://datanika.io/api/reference/\n- https://datanika.io/docs/mcp-server/\ndocs: https://datanika.io/api/reference/\nscopes:\n- name: catalog:read\n  description: Read catalog\n- name: connections:read\n  description: Read connections\n- name: notifications:read\n  description: Read notifications\n- name: pipelines:read\n  description: Read pipelines\n- name: runs:read\n  description: Read runs\n- name: schedules:read\n  description: Read schedules\n- name: transformations:read\n  description: Read transformations\n- name: uploads:read\n  description: Read uploads\n- name: connections:write\n  description: Create, modify, delete connections\n- name: notifications:write\n  description: Create, modify, delete notifications\n- name: pipelines:write\n  description: Create, modify, delete pipelines and trigger runs\n- name: runs:write\n\
  \  description: Create, modify, delete runs; cancel runs\n- name: schedules:write\n  description: Create, modify, delete schedules\n- name: transformations:write\n  description: Create, modify, delete transformations and trigger runs\n- name: uploads:write\n  description: Create, modify, delete uploads and trigger runs\nnote: Scopes from the live authorization server metadata (scopes_supported). The same scopes bound REST API keys\n  (\"Keys with no scopes have full access\"). The API Reference scope table uses singular names (connection:read,\n  run:execute, import) while the trigger examples and the authorization server use plural names (pipelines:write,\n  runs:write) - recorded as a documentation inconsistency. A client that asks for no recognised scope gets the eight\n  *:read scopes.\n"
source_yaml_url: https://artifacts.apis.io/datanika-io/scopes/datanika-io-scopes.yml
summary_line: 15 scopes
tags:
- Company
- Data Pipeline
- ELT
- dbt
- Data Integration
- Open Source
- MCP
- AI Agents
token_bound: false
token_urls: []
---
