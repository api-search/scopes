---
api_specs:
- filename: overlord-actions-api-openapi.yml
  format: yaml
  label: Forfeit Actions API
  slug: overlord-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-actions-api-openapi.yml
- filename: overlord-ai-api-openapi.yml
  format: yaml
  label: Forfeit AI API
  slug: overlord-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-ai-api-openapi.yml
- filename: overlord-capabilities-api-openapi.yml
  format: yaml
  label: Forfeit Capabilities API
  slug: overlord-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-capabilities-api-openapi.yml
- filename: overlord-health-api-openapi.yml
  format: yaml
  label: Forfeit Health API
  slug: overlord-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-health-api-openapi.yml
- filename: overlord-well-known-api-openapi.yml
  format: yaml
  label: Forfeit .well Known API
  slug: overlord-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.forfeit.app/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Forfeit Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Forfeit publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Forfeit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Forfeit
provider_slug: overlord
schemes: []
scope_count: 8
scope_names:
- goals:read
- goals:write
- appeals:write
- schedule:write
- data:read
- screen:write
- chat:write
- offline_access
scopes:
- description: 'See your goals: names, deadlines, stakes, status, history and appeal rules.'
  flows: []
  scope: goals:read
- description: Create new goals. It cannot directly change or settle an existing goal.
  flows: []
  scope: goals:write
- description: Submit check-ins, evidence, appeals, skips, edits, deletions and holidays. Overlord reviews every one; nothing is auto-approved.
  flows: []
  scope: appeals:write
- description: Add, change or remove reminders. It controls when you get nudged, never whether a goal is judged.
  flows: []
  scope: schedule:write
- description: Read your chat, health, calendar, location and saved places, but only sources you have already connected.
  flows: []
  scope: data:read
- description: Block apps now, or offer a timed unblock. An unblock only starts when you tap the notification on your phone.
  flows: []
  scope: screen:write
- description: Message Overlord, including photos and videos. Overlord can only use the other permissions this connection has.
  flows: []
  scope: chat:write
- description: Stay connected without signing in again.
  flows: []
  scope: offline_access
slug: overlord-scopes
source_filename: overlord-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.forfeit.app/docs/mcp\ndocs: https://www.forfeit.app/docs/mcp\nauthorization_server: https://mcp.forfeit.app\nscopes:\n- name: goals:read\n  description: 'See your goals: names, deadlines, stakes, status, history and appeal rules.'\n  actions:\n  - list_goals\n  - get_goal_stats\n  - get_goal_actions\n  - get_expired_goals\n  - get_request_status\n  - get_appeal_rules\n- name: goals:write\n  description: Create new goals. It cannot directly change or settle an existing goal.\n  actions:\n  - create_goal\n- name: appeals:write\n  description: Submit check-ins, evidence, appeals, skips, edits, deletions and holidays. Overlord reviews every one; nothing is auto-approved.\n  actions:\n  - request_approval\n  - request_skip\n  - request_edit\n  - request_deletion\n  - submit_evidence\n  - request_holiday\n- name: schedule:write\n  description: Add, change or remove reminders. It controls when you get nudged, never whether\
  \ a goal is judged.\n  actions:\n  - add_reminder\n  - update_reminder\n  - remove_reminder\n- name: data:read\n  description: Read your chat, health, calendar, location and saved places, but only sources you have already connected.\n  actions:\n  - get_chat_history\n  - get_location_history\n  - list_locations\n  - query_health_data\n  - query_calendar_data\n- name: screen:write\n  description: Block apps now, or offer a timed unblock. An unblock only starts when you tap the notification on your phone.\n  actions:\n  - block_apps\n  - unblock_apps\n- name: chat:write\n  description: Message Overlord, including photos and videos. Overlord can only use the other permissions this connection has.\n  actions:\n  - create_message_upload\n  - send_message\n- name: offline_access\n  description: Stay connected without signing in again.\n  actions: []\n"
source_yaml_url: https://artifacts.apis.io/overlord/scopes/overlord-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Habits
- Productivity
- Accountability
- Artificial Intelligence
- MCP
- Consumer
- Y Combinator
token_bound: false
token_urls: []
---
