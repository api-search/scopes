---
api_specs:
- filename: officely-directory-api-openapi.yml
  format: yaml
  label: Officely Directory API
  slug: officely-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-directory-api-openapi.yml
- filename: officely-insights-api-openapi.yml
  format: yaml
  label: Officely Insights API
  slug: officely-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-insights-api-openapi.yml
- filename: officely-offices-api-openapi.yml
  format: yaml
  label: Officely Offices API
  slug: officely-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-offices-api-openapi.yml
- filename: officely-work-statuses-api-openapi.yml
  format: yaml
  label: Officely Work statuses API
  slug: officely-work-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-work-statuses-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.officely.app/building/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Officely Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Officely publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Officely API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Officely
provider_slug: officely
schemes: []
scope_count: 2
scope_names:
- officely
- offline_access
scopes:
- description: The single OAuth scope for the Officely MCP server and HTTP API; what the agent can do follows the signed-in person's role.
  flows: []
  scope: officely
- description: Refresh-token access (refresh_token grant).
  flows: []
  scope: offline_access
slug: officely-scopes
source_filename: officely-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Officely OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://officely.app/.well-known/oauth-authorization-server\n- https://mcp.officely.app/.well-known/oauth-protected-resource\n- https://docs.officely.app/building/authentication\ndocs: https://docs.officely.app/building/authentication\nscopes:\n- name: officely\n  description: The single OAuth scope for the Officely MCP server and HTTP API; what the agent can do follows the signed-in person's role.\n  source: oauth-authorization-server scopes_supported\n- name: offline_access\n  description: Refresh-token access (refresh_token grant).\n  source: oauth-authorization-server scopes_supported\npermissions_note: Account API Tokens are not scoped by OAuth; their grants list named permissions such as booking.manage, booking.manage_self, approval.manage and account_api_token.manage, each applying to the account or one organisation.\n"
source_yaml_url: https://artifacts.apis.io/officely/scopes/officely-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Workplace Management
- Desk Booking
- Room Booking
- Hybrid Work
- Facilities
- MCP
- Webhook
token_bound: false
token_urls: []
---
