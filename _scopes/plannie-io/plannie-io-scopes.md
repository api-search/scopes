---
api_specs:
- filename: plannie-io-activity-api-openapi.yml
  format: yaml
  label: Plannie Activity API
  slug: plannie-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-activity-api-openapi.yml
- filename: plannie-io-check-ins-api-openapi.yml
  format: yaml
  label: Plannie Check Ins API
  slug: plannie-io-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-check-ins-api-openapi.yml
- filename: plannie-io-chores-api-openapi.yml
  format: yaml
  label: Plannie Chores API
  slug: plannie-io-chores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-chores-api-openapi.yml
- filename: plannie-io-events-api-openapi.yml
  format: yaml
  label: Plannie Events API
  slug: plannie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-events-api-openapi.yml
- filename: plannie-io-files-api-openapi.yml
  format: yaml
  label: Plannie Files API
  slug: plannie-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-files-api-openapi.yml
- filename: plannie-io-lists-api-openapi.yml
  format: yaml
  label: Plannie Lists API
  slug: plannie-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-lists-api-openapi.yml
- filename: plannie-io-meals-api-openapi.yml
  format: yaml
  label: Plannie Meals API
  slug: plannie-io-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-meals-api-openapi.yml
- filename: plannie-io-members-api-openapi.yml
  format: yaml
  label: Plannie Members API
  slug: plannie-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-members-api-openapi.yml
- filename: plannie-io-recipes-api-openapi.yml
  format: yaml
  label: Plannie Recipes API
  slug: plannie-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-recipes-api-openapi.yml
- filename: plannie-io-tasks-api-openapi.yml
  format: yaml
  label: Plannie Tasks API
  slug: plannie-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-tasks-api-openapi.yml
authorization_urls:
- https://api.plannie.io/oauth/authorize
description: ''
docs: https://plannie.io/developers/
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Plannie Scopes
name_suffix: OAuth Scopes
note: 'The same 13 scopes are selectable on API keys (Settings → Integrations) and on the OAuth consent screen; the developers page lists exactly the spec scopes. MCP troubleshooting: e.g. `create_event` needs `calendar.write`, any Files tool needs `files`.'
oauth_evidence: true
overview: 'Plannie publishes 13 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Plannie API on a user''s behalf.


  Tokens are issued from https://api.plannie.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Plannie
provider_slug: plannie-io
schemes:
- description: OAuth 2.1 authorization code + PKCE (S256) for MCP clients; public clients only.
  flows:
  - authorizationUrl: https://api.plannie.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.plannie.io/oauth/token
  name: oauth2
  source: openapi/plannie-io-openapi.yml
scope_count: 13
scope_names:
- activity.read
- calendar.read
- calendar.write
- checkins.read
- checkins.write
- chores.read
- files
- lists.read
- lists.write
- meals.read
- meals.write
- tasks.read
- tasks.write
scopes:
- description: Read the household activity feed
  flows:
  - authorizationCode
  scope: activity.read
- description: Read calendar events
  flows:
  - authorizationCode
  scope: calendar.read
- description: Create, change and delete calendar events
  flows:
  - authorizationCode
  scope: calendar.write
- description: Read check-ins
  flows:
  - authorizationCode
  scope: checkins.read
- description: Create check-ins
  flows:
  - authorizationCode
  scope: checkins.write
- description: Read chores
  flows:
  - authorizationCode
  scope: chores.read
- description: Read and manage the family document library
  flows:
  - authorizationCode
  scope: files
- description: Read lists
  flows:
  - authorizationCode
  scope: lists.read
- description: Add and check list items
  flows:
  - authorizationCode
  scope: lists.write
- description: Read the meal plan and recipes
  flows:
  - authorizationCode
  scope: meals.read
- description: Change the meal plan
  flows:
  - authorizationCode
  scope: meals.write
- description: Read tasks
  flows:
  - authorizationCode
  scope: tasks.read
- description: Create and complete tasks
  flows:
  - authorizationCode
  scope: tasks.write
slug: plannie-io-scopes
source_filename: plannie-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://plannie.io/developers/\nschemes:\n- name: oauth2\n  source: openapi/plannie-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.plannie.io/oauth/authorize\n    tokenUrl: https://api.plannie.io/oauth/token\n  description: OAuth 2.1 authorization code + PKCE (S256) for MCP clients; public\n    clients only.\nscopes:\n- scope: activity.read\n  description: Read the household activity feed\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: calendar.read\n  description: Read calendar events\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: calendar.write\n  description: Create, change and delete calendar events\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: checkins.read\n  description: Read check-ins\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n\
  - scope: checkins.write\n  description: Create check-ins\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: chores.read\n  description: Read chores\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: files\n  description: Read and manage the family document library\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: lists.read\n  description: Read lists\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: lists.write\n  description: Add and check list items\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: meals.read\n  description: Read the meal plan and recipes\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: meals.write\n  description: Change the meal plan\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: tasks.read\n\
  \  description: Read tasks\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\n- scope: tasks.write\n  description: Create and complete tasks\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/plannie-io-openapi.yml\ndocs: https://plannie.io/developers/\nnote: 'The same 13 scopes are selectable on API keys (Settings → Integrations) and\n  on the OAuth consent screen; the developers page lists exactly the spec scopes.\n  MCP troubleshooting: e.g. `create_event` needs `calendar.write`, any Files tool\n  needs `files`.'\n"
source_yaml_url: https://artifacts.apis.io/plannie-io/scopes/plannie-io-scopes.yml
summary_line: 13 scopes · authorizationCode
tags:
- Company
- Family Calendar
- Calendar Sync
- Household Organization
- Productivity
- Model Context Protocol
- AI Assistants
token_bound: false
token_urls:
- https://api.plannie.io/oauth/token
---
