---
api_specs:
- filename: rescuetime-resource-openapi-generated.yml
  format: yaml
  label: RescueTime Resource API
  slug: resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rescuetime/openapi/_ae-authored/rescuetime-resource-openapi-generated.yml
- filename: rescuetime-analytic-data-openapi-generated.yml
  format: yaml
  label: RescueTime Analytic Data API
  slug: analytic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rescuetime/openapi/_ae-authored/rescuetime-analytic-data-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.rescuetime.com/rtx/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: RescueTime Scopes
name_suffix: OAuth Scopes
note: 'MCP scopes_supported from https://www.rescuetime.com/.well-known/oauth-protected-resource: time_data, category_data, productivity_data, focustime_data, categorize_data, recategorize_data.'
oauth_evidence: true
overview: 'RescueTime publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the RescueTime API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RescueTime
provider_slug: rescuetime
schemes: []
scope_count: 8
scope_names:
- time_data
- category_data
- productivity_data
- alert_data
- highlight_data
- focustime_data
- categorize_data
- recategorize_data
scopes:
- description: Access activity history and summary time data or post offline time for the authorized user
  flows: []
  scope: time_data
- description: Access how much time the authorizing user spent in specific categories
  flows: []
  scope: category_data
- description: Access how much time the authorizing user spent in different productivity levels
  flows: []
  scope: productivity_data
- description: Access the authorizing user's alert history
  flows: []
  scope: alert_data
- description: Read from and post to the authorizing user's daily highlights list
  flows: []
  scope: highlight_data
- description: Access the authorizing user's Focus Session history and session starting and stopping
  flows: []
  scope: focustime_data
- description: 'MCP: categorization context and user-approved categories for Uncategorized activities'
  flows: []
  scope: categorize_data
- description: 'MCP: user-approved category changes, or a reset to the default, for named activities'
  flows: []
  scope: recategorize_data
slug: rescuetime-scopes
source_filename: rescuetime-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: RescueTime OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://www.rescuetime.com/rtx/developers\ndocs: https://www.rescuetime.com/rtx/developers\nscopes:\n- name: time_data\n  description: Access activity history and summary time data or post offline time for the authorized user\n  surfaces:\n  - analytic-data\n  - mcp\n- name: category_data\n  description: Access how much time the authorizing user spent in specific categories\n  surfaces:\n  - analytic-data\n  - mcp\n- name: productivity_data\n  description: Access how much time the authorizing user spent in different productivity levels\n  surfaces:\n  - analytic-data\n  - mcp\n- name: alert_data\n  description: Access the authorizing user's alert history\n  surfaces:\n  - analytic-data\n- name: highlight_data\n  description: Read from and post to the authorizing user's daily highlights list\n  surfaces:\n  - analytic-data\n- name: focustime_data\n  description: Access the authorizing user's Focus\
  \ Session history and session starting and stopping\n  surfaces:\n  - analytic-data\n  - mcp\n- name: categorize_data\n  description: 'MCP: categorization context and user-approved categories for Uncategorized activities'\n  surfaces:\n  - mcp\n  source: https://www.rescuetime.com/api-docs/authentication\n- name: recategorize_data\n  description: 'MCP: user-approved category changes, or a reset to the default, for named activities'\n  surfaces:\n  - mcp\n  source: https://www.rescuetime.com/api-docs/authentication\nnote: 'MCP scopes_supported from https://www.rescuetime.com/.well-known/oauth-protected-resource: time_data, category_data, productivity_data, focustime_data, categorize_data, recategorize_data.'\n"
source_yaml_url: https://artifacts.apis.io/rescuetime/scopes/rescuetime-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Time Tracking
- Productivity
- Focus
- Timesheets
- MCP
- Analytics
token_bound: false
token_urls: []
---
