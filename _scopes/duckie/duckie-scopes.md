---
api_specs:
- filename: duckie-agents-api-openapi.yml
  format: yaml
  label: Duckie Agents API
  slug: duckie-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-agents-api-openapi.yml
- filename: duckie-guardrails-api-openapi.yml
  format: yaml
  label: Duckie Guardrails API
  slug: duckie-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-guardrails-api-openapi.yml
- filename: duckie-guidelines-api-openapi.yml
  format: yaml
  label: Duckie Guidelines API
  slug: duckie-guidelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-guidelines-api-openapi.yml
- filename: duckie-runbooks-api-openapi.yml
  format: yaml
  label: Duckie Runbooks API
  slug: duckie-runbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-runbooks-api-openapi.yml
- filename: duckie-runs-api-openapi.yml
  format: yaml
  label: Duckie Runs API
  slug: duckie-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-runs-api-openapi.yml
- filename: duckie-tools-api-openapi.yml
  format: yaml
  label: Duckie Tools API
  slug: duckie-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-tools-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.duckie.ai/api/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Duckie Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to Duckie API keys (bearer) and to Duckie-issued OAuth access tokens used by Claude custom connectors on the MCP endpoint (https://docs.duckie.ai/api/mcp). The OpenAPI declares only an http bearer scheme, so these scopes come from the docs, not the contract.
oauth_evidence: true
overview: 'Duckie publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Duckie API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Duckie
provider_slug: duckie
schemes: []
scope_count: 8
scope_names:
- api:runs:read
- api:tools:read
- api:agents:read
- api:guidelines:read
- api:guardrails:read
- api:runbooks:read
- api:core:read
- api:core:write
scopes:
- description: Read runs and run tool filter options
  flows: []
  scope: api:runs:read
- description: Read tools
  flows: []
  scope: api:tools:read
- description: Read agents
  flows: []
  scope: api:agents:read
- description: Read guidelines
  flows: []
  scope: api:guidelines:read
- description: Read guardrails
  flows: []
  scope: api:guardrails:read
- description: Read runbooks
  flows: []
  scope: api:runbooks:read
- description: Read core objects through MCP (duckie_describe_core_objects, duckie_list_core_objects, duckie_get_core_object)
  flows: []
  scope: api:core:read
- description: Write core objects through MCP (duckie_create_core_object, duckie_update_core_object, duckie_delete_core_object)
  flows: []
  scope: api:core:write
slug: duckie-scopes
source_filename: duckie-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.duckie.ai/api/authentication\ndocs: https://docs.duckie.ai/api/authentication\nnote: Scopes are attached to Duckie API keys (bearer) and to Duckie-issued OAuth access tokens used by Claude custom connectors on the MCP endpoint (https://docs.duckie.ai/api/mcp). The OpenAPI declares only an http bearer scheme, so these scopes come from the docs, not the contract.\nscopes:\n- name: api:runs:read\n  description: Read runs and run tool filter options\n- name: api:tools:read\n  description: Read tools\n- name: api:agents:read\n  description: Read agents\n- name: api:guidelines:read\n  description: Read guidelines\n- name: api:guardrails:read\n  description: Read guardrails\n- name: api:runbooks:read\n  description: Read runbooks\n- name: api:core:read\n  description: Read core objects through MCP (duckie_describe_core_objects, duckie_list_core_objects, duckie_get_core_object)\n- name: api:core:write\n  description: Write\
  \ core objects through MCP (duckie_create_core_object, duckie_update_core_object, duckie_delete_core_object)\n"
source_yaml_url: https://artifacts.apis.io/duckie/scopes/duckie-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Customer Support
- Help Desk
- MCP
- Automation
token_bound: false
token_urls: []
---
