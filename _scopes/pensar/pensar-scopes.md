---
api_specs:
- filename: pensar-agentlogs-api-openapi.yml
  format: yaml
  label: Pensar Agent Logs API
  slug: pensar-agentlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-agentlogs-api-openapi.yml
- filename: pensar-applications-api-openapi.yml
  format: yaml
  label: Pensar Applications API
  slug: pensar-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-applications-api-openapi.yml
- filename: pensar-auth-api-openapi.yml
  format: yaml
  label: Pensar Auth API
  slug: pensar-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-auth-api-openapi.yml
- filename: pensar-domains-api-openapi.yml
  format: yaml
  label: Pensar Domains API
  slug: pensar-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-domains-api-openapi.yml
- filename: pensar-endpoints-api-openapi.yml
  format: yaml
  label: Pensar Endpoints API
  slug: pensar-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-endpoints-api-openapi.yml
- filename: pensar-fixes-api-openapi.yml
  format: yaml
  label: Pensar Fixes API
  slug: pensar-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-fixes-api-openapi.yml
- filename: pensar-incidents-api-openapi.yml
  format: yaml
  label: Pensar Incidents API
  slug: pensar-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-incidents-api-openapi.yml
- filename: pensar-issues-api-openapi.yml
  format: yaml
  label: Pensar Issues API
  slug: pensar-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-issues-api-openapi.yml
- filename: pensar-knowledgebase-api-openapi.yml
  format: yaml
  label: Pensar Knowledge Base API
  slug: pensar-knowledgebase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-knowledgebase-api-openapi.yml
- filename: pensar-pentests-api-openapi.yml
  format: yaml
  label: Pensar Pentests API
  slug: pensar-pentests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-pentests-api-openapi.yml
- filename: pensar-remediations-api-openapi.yml
  format: yaml
  label: Pensar Remediations API
  slug: pensar-remediations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-remediations-api-openapi.yml
- filename: pensar-topology-api-openapi.yml
  format: yaml
  label: Pensar Topology API
  slug: pensar-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-topology-api-openapi.yml
- filename: pensar-webhookendpoints-api-openapi.yml
  format: yaml
  label: Pensar Webhook Endpoints API
  slug: pensar-webhookendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-webhookendpoints-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.pensar.dev/console/api/overview/introduction
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pensar Scopes
name_suffix: OAuth Scopes
note: 'Not OAuth scopes: each Console API route names the workspace API key scope it requires (in its operation description); a key without it receives 403.'
oauth_evidence: true
overview: 'Pensar publishes 17 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pensar API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pensar
provider_slug: pensar
schemes: []
scope_count: 17
scope_names:
- fixes:read
- fixes:write
- incidents:read
- inventory:add
- inventory:read
- inventory:write
- issues:read
- issues:readComments
- issues:write
- issues:writeComments
- knowledge:read
- knowledge:write
- pentests:launch
- pentests:read
- reports:read
- settings:read
- settings:write
scopes:
- description: ''
  flows: []
  scope: fixes:read
- description: ''
  flows: []
  scope: fixes:write
- description: ''
  flows: []
  scope: incidents:read
- description: ''
  flows: []
  scope: inventory:add
- description: ''
  flows: []
  scope: inventory:read
- description: ''
  flows: []
  scope: inventory:write
- description: ''
  flows: []
  scope: issues:read
- description: ''
  flows: []
  scope: issues:readComments
- description: ''
  flows: []
  scope: issues:write
- description: ''
  flows: []
  scope: issues:writeComments
- description: ''
  flows: []
  scope: knowledge:read
- description: ''
  flows: []
  scope: knowledge:write
- description: ''
  flows: []
  scope: pentests:launch
- description: ''
  flows: []
  scope: pentests:read
- description: ''
  flows: []
  scope: reports:read
- description: ''
  flows: []
  scope: settings:read
- description: ''
  flows: []
  scope: settings:write
slug: pensar-scopes
source_filename: pensar-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Pensar API key scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.pensar.dev/console/api/overview/introduction\ndocs: https://docs.pensar.dev/console/api/overview/introduction\nkind: api-key-scopes\nnote: 'Not OAuth scopes: each Console API route names the workspace API key scope\n  it requires (in its operation description); a key without it receives 403.'\nscopes:\n- name: fixes:read\n- name: fixes:write\n- name: incidents:read\n- name: inventory:add\n- name: inventory:read\n- name: inventory:write\n- name: issues:read\n- name: issues:readComments\n- name: issues:write\n- name: issues:writeComments\n- name: knowledge:read\n- name: knowledge:write\n- name: pentests:launch\n- name: pentests:read\n- name: reports:read\n- name: settings:read\n- name: settings:write\n"
source_yaml_url: https://artifacts.apis.io/pensar/scopes/pensar-scopes.yml
summary_line: 17 scopes
tags:
- Company
- Security
- Penetration Testing
- Application Security
- Offensive Security
- AI Agents
- Vulnerability Management
- DevSecOps
token_bound: false
token_urls: []
---
