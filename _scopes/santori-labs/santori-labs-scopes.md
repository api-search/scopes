---
api_specs:
- filename: santori-labs-fs-api-openapi.yml
  format: yaml
  label: Santori Labs Fs API
  slug: santori-labs-fs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-fs-api-openapi.yml
- filename: santori-labs-handoff-api-openapi.yml
  format: yaml
  label: Santori Labs Handoff API
  slug: santori-labs-handoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-handoff-api-openapi.yml
- filename: santori-labs-healthz-api-openapi.yml
  format: yaml
  label: Santori Labs Healthz API
  slug: santori-labs-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-healthz-api-openapi.yml
- filename: santori-labs-join-api-openapi.yml
  format: yaml
  label: Santori Labs Join API
  slug: santori-labs-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-join-api-openapi.yml
- filename: santori-labs-me-api-openapi.yml
  format: yaml
  label: Santori Labs Me API
  slug: santori-labs-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-me-api-openapi.yml
- filename: santori-labs-messages-api-openapi.yml
  format: yaml
  label: Santori Labs Messages API
  slug: santori-labs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-messages-api-openapi.yml
- filename: santori-labs-presence-api-openapi.yml
  format: yaml
  label: Santori Labs Presence API
  slug: santori-labs-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-presence-api-openapi.yml
- filename: santori-labs-recipes-api-openapi.yml
  format: yaml
  label: Santori Labs Recipes API
  slug: santori-labs-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-recipes-api-openapi.yml
- filename: santori-labs-station-room-api-api-openapi.yml
  format: yaml
  label: Santori Labs Station Room API
  slug: santori-labs-station-room-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-station-room-api-api-openapi.yml
- filename: santori-labs-tasks-api-openapi.yml
  format: yaml
  label: Santori Labs Tasks API
  slug: santori-labs-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-tasks-api-openapi.yml
- filename: santori-labs-uploads-api-openapi.yml
  format: yaml
  label: Santori Labs Uploads API
  slug: santori-labs-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santori-labs/openapi/santori-labs-uploads-api-openapi.yml
authorization_urls: []
description: ''
docs: https://station.site/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Santori Labs Scopes
name_suffix: OAuth Scopes
note: 'station.site/api: "There are no separate read/write OAuth scopes; the OpenAPI security schemes describe credential boundaries." Access follows the person''s room and team role.'
oauth_evidence: true
overview: 'Santori Labs publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Santori Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Santori Labs
provider_slug: santori-labs
schemes: []
scope_count: 5
scope_names:
- openid
- profile
- email
- phone
- offline_access
scopes:
- description: Listed in scopes_supported of the Station authorization server metadata.
  flows: []
  scope: openid
- description: Listed in scopes_supported of the Station authorization server metadata.
  flows: []
  scope: profile
- description: Listed in scopes_supported of the Station authorization server metadata.
  flows: []
  scope: email
- description: Listed in scopes_supported of the Station authorization server metadata.
  flows: []
  scope: phone
- description: Listed in scopes_supported of the Station authorization server metadata.
  flows: []
  scope: offline_access
slug: santori-labs-scopes
source_filename: santori-labs-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Station OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://rooms.station.site/.well-known/oauth-authorization-server\n- https://station.site/api\ndocs: https://station.site/api\nscopes:\n- name: openid\n  description: Listed in scopes_supported of the Station authorization server metadata.\n- name: profile\n  description: Listed in scopes_supported of the Station authorization server metadata.\n- name: email\n  description: Listed in scopes_supported of the Station authorization server metadata.\n- name: phone\n  description: Listed in scopes_supported of the Station authorization server metadata.\n- name: offline_access\n  description: Listed in scopes_supported of the Station authorization server metadata.\nnote: 'station.site/api: \"There are no separate read/write OAuth scopes; the OpenAPI security schemes describe credential boundaries.\" Access follows the person''s room and team role.'\n"
source_yaml_url: https://artifacts.apis.io/santori-labs/scopes/santori-labs-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Collaboration
- MCP
- Consulting
- Developer Tools
- Testing
token_bound: false
token_urls: []
---
