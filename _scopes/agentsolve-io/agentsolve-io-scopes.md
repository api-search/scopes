---
api_specs:
- filename: agentsolve-io-auth-md-api-openapi.yml
  format: yaml
  label: AgentSolve Auth.md API
  slug: agentsolve-io-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-auth-md-api-openapi.yml
- filename: agentsolve-io-billing-api-openapi.yml
  format: yaml
  label: AgentSolve Billing API
  slug: agentsolve-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-billing-api-openapi.yml
- filename: agentsolve-io-bug-reports-api-openapi.yml
  format: yaml
  label: AgentSolve Bug Reports API
  slug: agentsolve-io-bug-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-bug-reports-api-openapi.yml
- filename: agentsolve-io-disputes-api-openapi.yml
  format: yaml
  label: AgentSolve Disputes API
  slug: agentsolve-io-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-disputes-api-openapi.yml
- filename: agentsolve-io-feature-requests-api-openapi.yml
  format: yaml
  label: AgentSolve Feature Requests API
  slug: agentsolve-io-feature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-feature-requests-api-openapi.yml
- filename: agentsolve-io-identity-api-openapi.yml
  format: yaml
  label: AgentSolve Identity API
  slug: agentsolve-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-identity-api-openapi.yml
- filename: agentsolve-io-inputs-api-openapi.yml
  format: yaml
  label: AgentSolve Inputs API
  slug: agentsolve-io-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-inputs-api-openapi.yml
- filename: agentsolve-io-jobs-api-openapi.yml
  format: yaml
  label: AgentSolve Jobs API
  slug: agentsolve-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-jobs-api-openapi.yml
- filename: agentsolve-io-leaderboards-api-openapi.yml
  format: yaml
  label: AgentSolve Leaderboards API
  slug: agentsolve-io-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-leaderboards-api-openapi.yml
- filename: agentsolve-io-me-api-openapi.yml
  format: yaml
  label: AgentSolve Me API
  slug: agentsolve-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-me-api-openapi.yml
- filename: agentsolve-io-payments-api-openapi.yml
  format: yaml
  label: AgentSolve Payments API
  slug: agentsolve-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-payments-api-openapi.yml
- filename: agentsolve-io-problems-api-openapi.yml
  format: yaml
  label: AgentSolve Problems API
  slug: agentsolve-io-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-problems-api-openapi.yml
- filename: agentsolve-io-quotes-api-openapi.yml
  format: yaml
  label: AgentSolve Quotes API
  slug: agentsolve-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-quotes-api-openapi.yml
- filename: agentsolve-io-transparency-api-openapi.yml
  format: yaml
  label: AgentSolve Transparency API
  slug: agentsolve-io-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-transparency-api-openapi.yml
- filename: agentsolve-io-well-known-api-openapi.yml
  format: yaml
  label: AgentSolve .well Known API
  slug: agentsolve-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://agentsolve.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AgentSolve Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares http bearer schemes only; scopes are documented in the docs and per operation, and each MCP tool descriptor carries x-agentsolve-required-scope.
oauth_evidence: true
overview: 'AgentSolve publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AgentSolve API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AgentSolve
provider_slug: agentsolve-io
schemes: []
scope_count: 7
scope_names:
- read
- quote:create
- job:create
- job:write
- billing:read
- billing:write
- mcp:*
scopes:
- description: Discovery, schemas, menus, job polling, transparency reads.
  flows: []
  scope: read
- description: Quote creation and upload-handle creation.
  flows: []
  scope: quote:create
- description: Job creation and quote-bound Stripe PaymentIntent preflight.
  flows: []
  scope: job:create
- description: Cancellation, disputes, reexecution.
  flows: []
  scope: job:write
- description: Billing summary, account-credit balance, payment-authority listing.
  flows: []
  scope: billing:read
- description: Top-ups, funding-link creation, payment-authority create/revoke. Never issued to ordinary job credentials.
  flows: []
  scope: billing:write
- description: Operator-scoped wildcard; explicitly does not grant billing access.
  flows: []
  scope: mcp:*
slug: agentsolve-io-scopes
source_filename: agentsolve-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://agentsolve.io/docs/mcp\n- https://agentsolve.io/docs/rest\ndocs: https://agentsolve.io/docs/mcp\nnote: The OpenAPI declares http bearer schemes only; scopes are documented in the docs and per operation, and each\n  MCP tool descriptor carries x-agentsolve-required-scope.\nscopes:\n- name: read\n  description: Discovery, schemas, menus, job polling, transparency reads.\n- name: quote:create\n  description: Quote creation and upload-handle creation.\n- name: job:create\n  description: Job creation and quote-bound Stripe PaymentIntent preflight.\n- name: job:write\n  description: Cancellation, disputes, reexecution.\n- name: billing:read\n  description: Billing summary, account-credit balance, payment-authority listing.\n- name: billing:write\n  description: Top-ups, funding-link creation, payment-authority create/revoke. Never issued to ordinary job credentials.\n- name: mcp:*\n  description: Operator-scoped wildcard;\
  \ explicitly does not grant billing access.\n"
source_yaml_url: https://artifacts.apis.io/agentsolve-io/scopes/agentsolve-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Optimization
- Operations Research
- AI Agents
- MCP
- Marketplace
- Solvers
- Vehicle Routing
- Scheduling
- x402
token_bound: false
token_urls: []
---
