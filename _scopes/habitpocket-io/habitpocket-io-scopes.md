---
api_specs:
- filename: habitpocket-io-publicaccount-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Account API
  slug: habitpocket-io-publicaccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicaccount-api-openapi.yml
- filename: habitpocket-io-publiccharts-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Charts API
  slug: habitpocket-io-publiccharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publiccharts-api-openapi.yml
- filename: habitpocket-io-publicentries-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Entries API
  slug: habitpocket-io-publicentries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicentries-api-openapi.yml
- filename: habitpocket-io-publichabits-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Habits API
  slug: habitpocket-io-publichabits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publichabits-api-openapi.yml
- filename: habitpocket-io-publiclayout-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Layout API
  slug: habitpocket-io-publiclayout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publiclayout-api-openapi.yml
- filename: habitpocket-io-publicsections-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Sections API
  slug: habitpocket-io-publicsections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicsections-api-openapi.yml
- filename: habitpocket-io-publicstats-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Stats API
  slug: habitpocket-io-publicstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicstats-api-openapi.yml
authorization_urls: []
description: ''
docs: https://habitpocket.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Habit Pocket Scopes
name_suffix: OAuth Scopes
note: The REST API is authenticated with a personal API key (no OAuth scopes); OAuth is documented only for the MCP server.
oauth_evidence: true
overview: 'Habit Pocket publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Habit Pocket API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Habit Pocket
provider_slug: habitpocket-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the hosted Habit Pocket MCP server on behalf of the consenting user; the only scope advertised in scopes_supported by the authorization-server and protected-resource metadata.
  flows: []
  scope: mcp
slug: habitpocket-io-scopes
source_filename: habitpocket-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.habitpocket.io/.well-known/oauth-authorization-server\ndocs: https://habitpocket.io/mcp/\napplies_to: https://api.habitpocket.io/mcp\nscopes:\n- name: mcp\n  description: Access to the hosted Habit Pocket MCP server on behalf of the consenting user; the only scope advertised in scopes_supported by the authorization-server and protected-resource metadata.\n  sources:\n  - https://api.habitpocket.io/.well-known/oauth-authorization-server\n  - https://api.habitpocket.io/.well-known/oauth-protected-resource\nnote: The REST API is authenticated with a personal API key (no OAuth scopes); OAuth is documented only for the MCP server.\n"
source_yaml_url: https://artifacts.apis.io/habitpocket-io/scopes/habitpocket-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Habit Tracking
- Personal Productivity
- Health and Wellness
- Quantified Self
- MCP
- REST API
token_bound: false
token_urls: []
---
