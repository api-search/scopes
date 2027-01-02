---
api_specs:
- filename: drumbeats-io-incidents-api-openapi.yml
  format: yaml
  label: Drumbeats.io Incidents API
  slug: drumbeats-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-incidents-api-openapi.yml
- filename: drumbeats-io-monitors-api-openapi.yml
  format: yaml
  label: Drumbeats.io Monitors API
  slug: drumbeats-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-monitors-api-openapi.yml
- filename: drumbeats-io-notification-channels-api-openapi.yml
  format: yaml
  label: Drumbeats.io Notification Channels API
  slug: drumbeats-io-notification-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-notification-channels-api-openapi.yml
- filename: drumbeats-io-notification-groups-api-openapi.yml
  format: yaml
  label: Drumbeats.io Notification Groups API
  slug: drumbeats-io-notification-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-notification-groups-api-openapi.yml
- filename: drumbeats-io-ping-api-openapi.yml
  format: yaml
  label: Drumbeats.io Ping API
  slug: drumbeats-io-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-ping-api-openapi.yml
- filename: drumbeats-io-projects-api-openapi.yml
  format: yaml
  label: Drumbeats.io Projects API
  slug: drumbeats-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-projects-api-openapi.yml
authorization_urls: []
description: ''
docs: https://drumbeats.io/docs/rest-api#pick-the-scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Drumbeats.io Scopes
name_suffix: OAuth Scopes
note: Account-scoped API keys carry these scopes; project-scoped keys behave as read plus monitor writes. The hosted MCP OAuth server advertises read, manage_monitors and manage_projects.
oauth_evidence: true
overview: 'Drumbeats.io publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Drumbeats.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Drumbeats.io
provider_slug: drumbeats-io
schemes: []
scope_count: 5
scope_names:
- read
- manage_monitors
- manage_projects
- manage_notifications
- destroy
scopes:
- description: Read every resource its projects expose
  flows: []
  scope: read
- description: Create, update, delete, and pause monitors. Manage status pages. Acknowledge and resolve incidents
  flows: []
  scope: manage_monitors
- description: Create, update, and delete projects
  flows: []
  scope: manage_projects
- description: Create, update, and delete notification channels and groups
  flows: []
  scope: manage_notifications
- description: Required, together with the OWNER role, to delete a project, a notification channel, or a group
  flows: []
  scope: destroy
slug: drumbeats-io-scopes
source_filename: drumbeats-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://drumbeats.io/docs/rest-api\n- https://api.drumbeats.io/.well-known/oauth-authorization-server\n- https://api.drumbeats.io/.well-known/oauth-protected-resource/mcp\ndocs: https://drumbeats.io/docs/rest-api#pick-the-scopes\nnote: Account-scoped API keys carry these scopes; project-scoped keys behave as read plus monitor writes. The hosted MCP OAuth server advertises read, manage_monitors\n  and manage_projects.\nscopes:\n- name: read\n  description: Read every resource its projects expose\n- name: manage_monitors\n  description: Create, update, delete, and pause monitors. Manage status pages. Acknowledge and resolve incidents\n- name: manage_projects\n  description: Create, update, and delete projects\n- name: manage_notifications\n  description: Create, update, and delete notification channels and groups\n- name: destroy\n  description: Required, together with the OWNER role, to delete a project, a notification channel,\
  \ or a group\n"
source_yaml_url: https://artifacts.apis.io/drumbeats-io/scopes/drumbeats-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Monitoring
- Cron Jobs
- Heartbeat Monitoring
- Uptime Monitoring
- Incident Management
- Alerting
- MCP
- DevOps
token_bound: false
token_urls: []
---
