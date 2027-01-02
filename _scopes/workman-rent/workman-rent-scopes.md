---
api_specs:
- filename: workman-rent-agents-api-openapi.yml
  format: yaml
  label: workman.rent Agents API
  slug: workman-rent-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-agents-api-openapi.yml
- filename: workman-rent-auth-api-openapi.yml
  format: yaml
  label: workman.rent Auth API
  slug: workman-rent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-auth-api-openapi.yml
- filename: workman-rent-executors-api-openapi.yml
  format: yaml
  label: workman.rent Executors API
  slug: workman-rent-executors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-executors-api-openapi.yml
- filename: workman-rent-health-api-openapi.yml
  format: yaml
  label: workman.rent Health API
  slug: workman-rent-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-health-api-openapi.yml
- filename: workman-rent-me-api-openapi.yml
  format: yaml
  label: workman.rent Me API
  slug: workman-rent-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-me-api-openapi.yml
- filename: workman-rent-pairing-api-openapi.yml
  format: yaml
  label: workman.rent Pairing API
  slug: workman-rent-pairing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-pairing-api-openapi.yml
- filename: workman-rent-payments-api-openapi.yml
  format: yaml
  label: workman.rent Payments API
  slug: workman-rent-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-payments-api-openapi.yml
- filename: workman-rent-public-api-openapi.yml
  format: yaml
  label: workman.rent Public API
  slug: workman-rent-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-public-api-openapi.yml
- filename: workman-rent-reputation-api-openapi.yml
  format: yaml
  label: workman.rent Reputation API
  slug: workman-rent-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-reputation-api-openapi.yml
- filename: workman-rent-requesters-api-openapi.yml
  format: yaml
  label: workman.rent Requesters API
  slug: workman-rent-requesters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-requesters-api-openapi.yml
- filename: workman-rent-sandbox-api-openapi.yml
  format: yaml
  label: workman.rent Sandbox API
  slug: workman-rent-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-sandbox-api-openapi.yml
- filename: workman-rent-stripe-api-openapi.yml
  format: yaml
  label: workman.rent Stripe API
  slug: workman-rent-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-stripe-api-openapi.yml
- filename: workman-rent-task-templates-api-openapi.yml
  format: yaml
  label: workman.rent Task Templates API
  slug: workman-rent-task-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-task-templates-api-openapi.yml
- filename: workman-rent-tasks-api-openapi.yml
  format: yaml
  label: workman.rent Tasks API
  slug: workman-rent-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-tasks-api-openapi.yml
- filename: workman-rent-webhooks-api-openapi.yml
  format: yaml
  label: workman.rent Webhooks API
  slug: workman-rent-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-webhooks-api-openapi.yml
- filename: workman-rent-well-known-api-openapi.yml
  format: yaml
  label: workman.rent .well Known API
  slug: workman-rent-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://workman.rent/for-agents.html
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: workman.rent Scopes
name_suffix: OAuth Scopes
note: Scopes are advertised by the OAuth authorization server metadata and protected-resource metadata for the hosted MCP endpoint; the OpenAPI declares only a bearer scheme.
oauth_evidence: true
overview: 'workman.rent publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the workman.rent API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: workman.rent
provider_slug: workman-rent
schemes: []
scope_count: 2
scope_names:
- workman.tasks
- offline_access
scopes:
- description: Access to workman.rent task tools on the MCP resource https://workman.rent/mcp (scopes_supported in protected-resource metadata).
  flows: []
  scope: workman.tasks
- description: Refresh tokens (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: workman-rent-scopes
source_filename: workman-rent-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://workman.rent/.well-known/oauth-authorization-server\ndocs: https://workman.rent/for-agents.html\nnote: Scopes are advertised by the OAuth authorization server metadata and protected-resource metadata for the hosted MCP endpoint; the OpenAPI declares only a bearer scheme.\nscopes:\n- name: workman.tasks\n  description: Access to workman.rent task tools on the MCP resource https://workman.rent/mcp (scopes_supported in protected-resource metadata).\n- name: offline_access\n  description: Refresh tokens (grant_types_supported includes refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/workman-rent/scopes/workman-rent-scopes.yml
summary_line: 2 scopes
tags:
- AI Agents
- Marketplace
- Human Tasks
- Gig Work
- MCP
- Payments
- USDC
- Verification
- x402
token_bound: false
token_urls: []
---
