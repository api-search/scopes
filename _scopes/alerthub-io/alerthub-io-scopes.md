---
api_specs:
- filename: alerthub-io-event-api-openapi.yml
  format: yaml
  label: AlertHub Event API
  slug: alerthub-io-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-event-api-openapi.yml
- filename: alerthub-io-profiles-api-openapi.yml
  format: yaml
  label: AlertHub Profiles API
  slug: alerthub-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-profiles-api-openapi.yml
- filename: alerthub-io-schedule-api-openapi.yml
  format: yaml
  label: AlertHub Schedule API
  slug: alerthub-io-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-schedule-api-openapi.yml
authorization_urls: []
description: ''
docs: https://alerthub.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AlertHub Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AlertHub publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AlertHub API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AlertHub
provider_slug: alerthub-io
schemes: []
scope_count: 4
scope_names:
- alerts:write
- schedules:write
- alerts:read
- profiles:read
scopes:
- description: send_alert - Dispatch immediate multi-channel notifications.
  flows: []
  scope: alerts:write
- description: schedule_alert - Create future or recurring reminders.
  flows: []
  scope: schedules:write
- description: list_recent_events - Inspect up to 20 recent AlertHub events.
  flows: []
  scope: alerts:read
- description: list_profiles & alerthub://profiles - Read notification profiles and enabled channels.
  flows: []
  scope: profiles:read
slug: alerthub-io-scopes
source_filename: alerthub-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://alerthub.io/.well-known/oauth-authorization-server\ndocs: https://alerthub.io/docs\napplies_to: hosted MCP server https://alerthub.io/mcp (REST /api/* uses X-API-KEY, not OAuth)\nscopes:\n- name: alerts:write\n  description: send_alert - Dispatch immediate multi-channel notifications.\n- name: schedules:write\n  description: schedule_alert - Create future or recurring reminders.\n- name: alerts:read\n  description: list_recent_events - Inspect up to 20 recent AlertHub events.\n- name: profiles:read\n  description: list_profiles & alerthub://profiles - Read notification profiles and enabled channels.\n"
source_yaml_url: https://artifacts.apis.io/alerthub-io/scopes/alerthub-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Alerting
- Notification
- DevOps
- Monitoring
- Webhook
- MCP
- Scheduling
token_bound: false
token_urls: []
---
