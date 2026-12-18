---
api_specs:
- filename: dreamteam-find-records-api-openapi.yml
  format: yaml
  label: Dreamteam Find Records API
  slug: dreamteam-find-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-find-records-api-openapi.yml
- filename: dreamteam-pipelines-api-openapi.yml
  format: yaml
  label: Dreamteam Pipelines API
  slug: dreamteam-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-pipelines-api-openapi.yml
- filename: dreamteam-records-api-openapi.yml
  format: yaml
  label: Dreamteam Records API
  slug: dreamteam-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-records-api-openapi.yml
- filename: dreamteam-schema-api-openapi.yml
  format: yaml
  label: Dreamteam Schema API
  slug: dreamteam-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-schema-api-openapi.yml
- filename: dreamteam-tasks-api-openapi.yml
  format: yaml
  label: Dreamteam Tasks API
  slug: dreamteam-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-tasks-api-openapi.yml
- filename: dreamteam-users-api-openapi.yml
  format: yaml
  label: Dreamteam Users API
  slug: dreamteam-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://support.dreamteam.ai/articles/1789091772-dreamteam-crm-mcp-documentation
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Dreamteam Scopes
name_suffix: OAuth Scopes
note: Scopes are read from the MCP server's RFC 9728 protected-resource metadata (GET, HTTP 200, application/json). The REST API OpenAPI declares only an http bearer scheme with no scopes, and the docs publish no scope reference page.
oauth_evidence: true
overview: 'Dreamteam publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dreamteam API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dreamteam
provider_slug: dreamteam
schemes: []
scope_count: 2
scope_names:
- object.read
- object.write
scopes:
- description: Read CRM objects (the MCP docs list 13 read-only tools).
  flows: []
  scope: object.read
- description: Create, update and delete CRM objects (the MCP docs list 4 write and delete tools - object_create, object_update, object_delete, object_batch).
  flows: []
  scope: object.write
slug: dreamteam-scopes
source_filename: dreamteam-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: https://mcp.dreamteamcrm.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://support.dreamteam.ai/articles/1789091772-dreamteam-crm-mcp-documentation\nnote: Scopes are read from the MCP server's RFC 9728 protected-resource metadata (GET, HTTP 200, application/json). The REST API OpenAPI declares only an http bearer scheme with no scopes, and the docs publish no scope reference page.\nauthorization_servers:\n- https://api.dreamteamcrm.ai\nscopes:\n- name: object.read\n  surface: MCP\n  description: Read CRM objects (the MCP docs list 13 read-only tools).\n- name: object.write\n  surface: MCP\n  description: Create, update and delete CRM objects (the MCP docs list 4 write and delete tools - object_create, object_update, object_delete, object_batch).\n"
source_yaml_url: https://artifacts.apis.io/dreamteam/scopes/dreamteam-scopes.yml
summary_line: 2 scopes
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- AI Agents
- B2B
- MCP
token_bound: false
token_urls: []
---
