---
api_specs:
- filename: pndr-io-activity-api-openapi.yml
  format: yaml
  label: Pndr Activity API
  slug: pndr-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-activity-api-openapi.yml
- filename: pndr-io-attachments-api-openapi.yml
  format: yaml
  label: Pndr Attachments API
  slug: pndr-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-attachments-api-openapi.yml
- filename: pndr-io-bots-api-openapi.yml
  format: yaml
  label: Pndr Bots API
  slug: pndr-io-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-bots-api-openapi.yml
- filename: pndr-io-calendar-api-openapi.yml
  format: yaml
  label: Pndr Calendar API
  slug: pndr-io-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-calendar-api-openapi.yml
- filename: pndr-io-checklist-api-openapi.yml
  format: yaml
  label: Pndr Checklist API
  slug: pndr-io-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-checklist-api-openapi.yml
- filename: pndr-io-comments-api-openapi.yml
  format: yaml
  label: Pndr Comments API
  slug: pndr-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-comments-api-openapi.yml
- filename: pndr-io-dashboard-api-openapi.yml
  format: yaml
  label: Pndr Dashboard API
  slug: pndr-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-dashboard-api-openapi.yml
- filename: pndr-io-habits-api-openapi.yml
  format: yaml
  label: Pndr Habits API
  slug: pndr-io-habits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-habits-api-openapi.yml
- filename: pndr-io-ideas-api-openapi.yml
  format: yaml
  label: Pndr Ideas API
  slug: pndr-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-ideas-api-openapi.yml
- filename: pndr-io-logs-api-openapi.yml
  format: yaml
  label: Pndr Logs API
  slug: pndr-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-logs-api-openapi.yml
- filename: pndr-io-packages-api-openapi.yml
  format: yaml
  label: Pndr Packages API
  slug: pndr-io-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-packages-api-openapi.yml
- filename: pndr-io-search-api-openapi.yml
  format: yaml
  label: Pndr Search API
  slug: pndr-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-search-api-openapi.yml
- filename: pndr-io-settings-api-openapi.yml
  format: yaml
  label: Pndr Settings API
  slug: pndr-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-settings-api-openapi.yml
- filename: pndr-io-sports-api-openapi.yml
  format: yaml
  label: Pndr Sports API
  slug: pndr-io-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-sports-api-openapi.yml
- filename: pndr-io-tags-api-openapi.yml
  format: yaml
  label: Pndr Tags API
  slug: pndr-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-tags-api-openapi.yml
- filename: pndr-io-thoughts-api-openapi.yml
  format: yaml
  label: Pndr Thoughts API
  slug: pndr-io-thoughts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pndr-io/openapi/pndr-io-thoughts-api-openapi.yml
authorization_urls: []
description: ''
docs: https://pndr.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pndr Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Pndr publishes 27 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pndr API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pndr
provider_slug: pndr-io
schemes: []
scope_count: 27
scope_names:
- '*'
- ideas:read
- ideas:write
- ideas:comment
- ideas:manage
- habits:read
- habits:write
- thoughts:read
- thoughts:write
- logs:read
- logs:write
- packages:read
- packages:write
- patterns:read
- patterns:write
- tags:read
- tags:write
- lists:read
- lists:write
- checklist:read
- checklist:write
- attachments:read
- attachments:write
- stocks:read
- stocks:write
- activity:read
- admin:read
scopes:
- description: Full Access (all permissions)
  flows: []
  scope: '*'
- description: View ideas, kanban board, accomplishments
  flows: []
  scope: ideas:read
- description: Create and update ideas
  flows: []
  scope: ideas:write
- description: Add and delete comments on ideas
  flows: []
  scope: ideas:comment
- description: Complete, reopen, archive, delete ideas
  flows: []
  scope: ideas:manage
- description: View habits, completions, and streaks
  flows: []
  scope: habits:read
- description: Create, update, complete habits
  flows: []
  scope: habits:write
- description: View thoughts and journal entries
  flows: []
  scope: thoughts:read
- description: Create, update, delete thoughts
  flows: []
  scope: thoughts:write
- description: View bot and system logs
  flows: []
  scope: logs:read
- description: Create and delete bot and system logs
  flows: []
  scope: logs:write
- description: View tracked packages
  flows: []
  scope: packages:read
- description: Manage tracked packages
  flows: []
  scope: packages:write
- description: View patterns in ideas and thoughts
  flows: []
  scope: patterns:read
- description: Manage patterns
  flows: []
  scope: patterns:write
- description: View tags
  flows: []
  scope: tags:read
- description: Create and delete tags
  flows: []
  scope: tags:write
- description: View lists and their items
  flows: []
  scope: lists:read
- description: Create, update, archive, delete lists and their items
  flows: []
  scope: lists:write
- description: View checklist items
  flows: []
  scope: checklist:read
- description: Manage checklist items
  flows: []
  scope: checklist:write
- description: View attachments on ideas
  flows: []
  scope: attachments:read
- description: Upload and delete attachments
  flows: []
  scope: attachments:write
- description: View stock watchlist and live quotes
  flows: []
  scope: stocks:read
- description: Add, remove, and reorder watchlist tickers
  flows: []
  scope: stocks:write
- description: View recent activity across ideas, thoughts, habits, and packages
  flows: []
  scope: activity:read
- description: Restricted to Pndr admin accounts; never offered to anyone else; unlocks read-only, metadata-only admin tools.
  flows: []
  scope: admin:read
slug: pndr-io-scopes
source_filename: pndr-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Pndr OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://pndr.io/docs\n- https://pndr.io/.well-known/mcp/server-card.json\ndocs: https://pndr.io/docs\nscheme: OAuth2 / API client scopes (the REST API needs the same scopes as the matching MCP tool; REST endpoints with no matching tool need Full Access *)\nscopes:\n- name: '*'\n  description: Full Access (all permissions)\n- name: ideas:read\n  description: View ideas, kanban board, accomplishments\n- name: ideas:write\n  description: Create and update ideas\n- name: ideas:comment\n  description: Add and delete comments on ideas\n- name: ideas:manage\n  description: Complete, reopen, archive, delete ideas\n- name: habits:read\n  description: View habits, completions, and streaks\n- name: habits:write\n  description: Create, update, complete habits\n- name: thoughts:read\n  description: View thoughts and journal entries\n- name: thoughts:write\n  description: Create, update, delete thoughts\n- name:\
  \ logs:read\n  description: View bot and system logs\n- name: logs:write\n  description: Create and delete bot and system logs\n- name: packages:read\n  description: View tracked packages\n- name: packages:write\n  description: Manage tracked packages\n- name: patterns:read\n  description: View patterns in ideas and thoughts\n- name: patterns:write\n  description: Manage patterns\n- name: tags:read\n  description: View tags\n- name: tags:write\n  description: Create and delete tags\n- name: lists:read\n  description: View lists and their items\n- name: lists:write\n  description: Create, update, archive, delete lists and their items\n- name: checklist:read\n  description: View checklist items\n- name: checklist:write\n  description: Manage checklist items\n- name: attachments:read\n  description: View attachments on ideas\n- name: attachments:write\n  description: Upload and delete attachments\n- name: stocks:read\n  description: View stock watchlist and live quotes\n- name: stocks:write\n\
  \  description: Add, remove, and reorder watchlist tickers\n- name: activity:read\n  description: View recent activity across ideas, thoughts, habits, and packages\n- name: admin:read\n  description: Restricted to Pndr admin accounts; never offered to anyone else; unlocks read-only, metadata-only admin tools.\n"
source_yaml_url: https://artifacts.apis.io/pndr-io/scopes/pndr-io-scopes.yml
summary_line: 27 scopes
tags:
- Productivity
- Task Management
- Habit Tracking
- Journaling
- MCP
- Personal Information Management
- Calendar
token_bound: false
token_urls: []
---
