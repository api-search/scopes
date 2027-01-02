---
api_specs:
- filename: bestcall-dev-account-api-openapi.yml
  format: yaml
  label: BestCall Account API
  slug: bestcall-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-account-api-openapi.yml
- filename: bestcall-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: BestCall Agent sign-up API
  slug: bestcall-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-agent-sign-up-api-openapi.yml
- filename: bestcall-dev-companies-api-openapi.yml
  format: yaml
  label: BestCall Companies API
  slug: bestcall-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-companies-api-openapi.yml
- filename: bestcall-dev-coverage-api-openapi.yml
  format: yaml
  label: BestCall Coverage API
  slug: bestcall-dev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-coverage-api-openapi.yml
- filename: bestcall-dev-events-api-openapi.yml
  format: yaml
  label: BestCall Events API
  slug: bestcall-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-events-api-openapi.yml
- filename: bestcall-dev-monitors-api-openapi.yml
  format: yaml
  label: BestCall Monitors API
  slug: bestcall-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-monitors-api-openapi.yml
- filename: bestcall-dev-people-api-openapi.yml
  format: yaml
  label: BestCall People API
  slug: bestcall-dev-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-people-api-openapi.yml
- filename: bestcall-dev-phone-api-openapi.yml
  format: yaml
  label: BestCall Phone API
  slug: bestcall-dev-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-phone-api-openapi.yml
- filename: bestcall-dev-tasks-api-openapi.yml
  format: yaml
  label: BestCall Tasks API
  slug: bestcall-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-tasks-api-openapi.yml
- filename: bestcall-dev-webhooks-api-openapi.yml
  format: yaml
  label: BestCall Webhooks API
  slug: bestcall-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://bestcall.dev/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BestCall Scopes
name_suffix: OAuth Scopes
note: OAuth applies to MCP client sign-in; REST /v1 calls use bearer API keys. Key permissions (products, read only, daily limit) are set per key on the console, not as OAuth scopes.
oauth_evidence: true
overview: 'BestCall publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BestCall API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BestCall
provider_slug: bestcall-dev
schemes: []
scope_count: 5
scope_names:
- phone:read
- openid
- profile
- email
- offline_access
scopes:
- description: Scope advertised by the BestCall MCP server protected-resource metadata.
  flows: []
  scope: phone:read
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: bestcall-dev-scopes
source_filename: bestcall-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://bestcall.dev/.well-known/oauth-protected-resource/mcp\ndocs: https://bestcall.dev/docs/mcp\nscopes:\n- name: phone:read\n  description: Scope advertised by the BestCall MCP server protected-resource metadata.\n  source: https://bestcall.dev/.well-known/oauth-protected-resource\n- name: openid\n  source: https://bestcall.dev/.well-known/oauth-authorization-server\n- name: profile\n  source: https://bestcall.dev/.well-known/oauth-authorization-server\n- name: email\n  source: https://bestcall.dev/.well-known/oauth-authorization-server\n- name: offline_access\n  source: https://bestcall.dev/.well-known/oauth-authorization-server\nnote: OAuth applies to MCP client sign-in; REST /v1 calls use bearer API keys. Key permissions (products, read only, daily limit) are set per key on the console, not as OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/bestcall-dev/scopes/bestcall-dev-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Phone Numbers
- Phone Validation
- Data Enrichment
- Business Data
- WhatsApp
- Brazil
- MCP
- AI Agents
- Reverse Phone Lookup
token_bound: false
token_urls: []
---
