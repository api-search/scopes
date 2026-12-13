---
api_specs:
- filename: la-suite-authentication-api-openapi.yml
  format: yaml
  label: La Suite Authentication API
  slug: la-suite-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-authentication-api-openapi.yml
- filename: la-suite-items-api-openapi.yml
  format: yaml
  label: La Suite Items API
  slug: la-suite-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-items-api-openapi.yml
- filename: la-suite-metrics-api-openapi.yml
  format: yaml
  label: La Suite Metrics API
  slug: la-suite-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-metrics-api-openapi.yml
- filename: la-suite-rooms-api-openapi.yml
  format: yaml
  label: La Suite Rooms API
  slug: la-suite-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-rooms-api-openapi.yml
- filename: la-suite-users-api-openapi.yml
  format: yaml
  label: La Suite Users API
  slug: la-suite-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-suite/openapi/la-suite-users-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: La Suite Scopes
name_suffix: OAuth Scopes
note: Scopes are documented in info.description of the Meet External API spec; the token is a JWT from operation generateToken (application-delegated, bearer), not a declared oauth2 securityScheme.
oauth_evidence: true
overview: 'La Suite publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the La Suite API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: La Suite
provider_slug: la-suite
schemes: []
scope_count: 5
scope_names:
- rooms:list
- rooms:retrieve
- rooms:create
- rooms:update
- rooms:delete
scopes:
- description: List rooms accessible to the delegated user.
  flows: []
  scope: rooms:list
- description: Retrieve details of a specific room.
  flows: []
  scope: rooms:retrieve
- description: Create new rooms.
  flows: []
  scope: rooms:create
- description: Update the access level and configuration of existing rooms.
  flows: []
  scope: rooms:update
- description: Delete rooms the delegated user owns.
  flows: []
  scope: rooms:delete
slug: la-suite-scopes
source_filename: la-suite-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: La Suite Visio External API scopes\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://raw.githubusercontent.com/suitenumerique/meet/main/docs/reference/openapi.yaml\nnote: Scopes are documented in info.description of the Meet External API spec; the token is a JWT from operation generateToken (application-delegated, bearer), not a declared oauth2 securityScheme.\nscopes:\n- name: rooms:list\n  description: List rooms accessible to the delegated user.\n- name: rooms:retrieve\n  description: Retrieve details of a specific room.\n- name: rooms:create\n  description: Create new rooms.\n- name: rooms:update\n  description: Update the access level and configuration of existing rooms.\n- name: rooms:delete\n  description: Delete rooms the delegated user owns.\n"
source_yaml_url: https://artifacts.apis.io/la-suite/scopes/la-suite-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Government
- France
- Open Source
- Collaboration
- Video Conferencing
- File Storage
- Productivity
token_bound: false
token_urls: []
---
