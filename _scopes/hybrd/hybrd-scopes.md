---
api_specs:
- filename: hybrd-content-api-openapi.yml
  format: yaml
  label: HYBRD Content API
  slug: hybrd-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybrd/openapi/hybrd-content-api-openapi.yml
- filename: hybrd-discovery-api-openapi.yml
  format: yaml
  label: HYBRD Discovery API
  slug: hybrd-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybrd/openapi/hybrd-discovery-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.hybrd.com/docs/tools
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: HYBRD Scopes
name_suffix: OAuth Scopes
note: The same eight scopes are listed in `scopes_supported` of https://mcp.hybrd.com/.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server (both 200 on 2026-12-16). "Omit `scope` to request every scope; otherwise send a space-delimited subset."
oauth_evidence: true
overview: 'HYBRD publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the HYBRD API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HYBRD
provider_slug: hybrd
schemes: []
scope_count: 8
scope_names:
- profile:read
- profile:write
- workouts:read
- workouts:write
- integrations:read
- integrations:write
- health:read
- health:write
scopes:
- description: View profile facts, benchmarks, and remaining onboarding work.
  flows: []
  scope: profile:read
- description: Update profile facts, body weight, timezone, and benchmarks.
  flows: []
  scope: profile:write
- description: View scheduled and completed workouts and training plans.
  flows: []
  scope: workouts:read
- description: Create, update, complete, and delete scheduled or completed workouts.
  flows: []
  scope: workouts:write
- description: View connected and available fitness integrations.
  flows: []
  scope: integrations:read
- description: Connect and disconnect fitness integrations. Apple Health cannot be connected through MCP; it requires the iOS app.
  flows: []
  scope: integrations:write
- description: View health data that HYBRD has synced from connected devices.
  flows: []
  scope: health:read
- description: Record health data into the HYBRD account.
  flows: []
  scope: health:write
slug: hybrd-scopes
source_filename: hybrd-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: HYBRD OAuth scopes\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://www.hybrd.com/resources/mcp-setup/skill.md\ndocs: https://www.hybrd.com/docs/tools\napplies_to: HYBRD MCP Server (https://mcp.hybrd.com/mcp)\nnote: The same eight scopes are listed in `scopes_supported` of https://mcp.hybrd.com/.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server (both 200 on 2026-12-16). \"Omit `scope` to request every scope; otherwise send a space-delimited subset.\"\nscopes:\n- name: profile:read\n  description: View profile facts, benchmarks, and remaining onboarding work.\n  tools: [get_profile, list_benchmarks, get_stripe_checkout_link]\n- name: profile:write\n  description: Update profile facts, body weight, timezone, and benchmarks.\n  tools: [update_profile, upsert_benchmarks]\n- name: workouts:read\n  description: View scheduled and completed workouts and training plans.\n  tools: [list_workouts, get_scheduled_workout, get_completed_workout,\
  \ get_plan_outline, search_exercises]\n- name: workouts:write\n  description: Create, update, complete, and delete scheduled or completed workouts.\n  tools: [create_workout, update_scheduled_workout, update_completed_workout, complete_scheduled_workout, delete_workout]\n- name: integrations:read\n  description: View connected and available fitness integrations.\n  tools: [list_integrations]\n- name: integrations:write\n  description: Connect and disconnect fitness integrations. Apple Health cannot be connected through MCP; it requires the iOS app.\n  tools: [connect_integration, disconnect_integration]\n- name: health:read\n  description: View health data that HYBRD has synced from connected devices.\n  tools: []\n- name: health:write\n  description: Record health data into the HYBRD account.\n  tools: []\n"
source_yaml_url: https://artifacts.apis.io/hybrd/scopes/hybrd-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Fitness
- AI Coaching
- Training Plans
- Wearables
- Model Context Protocol
- Health
- Consumer
token_bound: false
token_urls: []
---
