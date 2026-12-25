---
api_specs:
- filename: hookpie-account-api-openapi.yml
  format: yaml
  label: Hookpie Account API
  slug: hookpie-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-account-api-openapi.yml
- filename: hookpie-accounts-api-openapi.yml
  format: yaml
  label: Hookpie Accounts API
  slug: hookpie-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-accounts-api-openapi.yml
- filename: hookpie-i-api-openapi.yml
  format: yaml
  label: Hookpie I API
  slug: hookpie-i-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-i-api-openapi.yml
- filename: hookpie-inboxes-api-openapi.yml
  format: yaml
  label: Hookpie Inboxes API
  slug: hookpie-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-inboxes-api-openapi.yml
- filename: hookpie-pricing-api-openapi.yml
  format: yaml
  label: Hookpie Pricing API
  slug: hookpie-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-pricing-api-openapi.yml
- filename: hookpie-usage-api-openapi.yml
  format: yaml
  label: Hookpie Usage API
  slug: hookpie-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-usage-api-openapi.yml
authorization_urls: []
description: ''
docs: https://hookpie.com/.well-known/api-onboarding
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hookpie Scopes
name_suffix: OAuth Scopes
note: Scopes and descriptions read from the published scopes document (HTTP 200, 2026-12-18), linked from apis.json as X-OAuthScopes-JSON; they match scopes_supported in the RFC 8414 metadata. The OpenAPI declares only bearer auth. "API keys are not scoped." A token missing a scope answers insufficient_scope with required_scope (https://hookpie.com/problems/).
oauth_evidence: true
overview: 'Hookpie publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hookpie API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hookpie
provider_slug: hookpie
schemes: []
scope_count: 3
scope_names:
- inbox:read
- inbox:manage
- account:read
scopes:
- description: List your Hookpie inboxes and read, wait for and acknowledge the webhooks they captured.
  flows: []
  scope: inbox:read
- description: Create, change, relay and delete inboxes. Events beyond the free allowance spend your prepaid balance.
  flows: []
  scope: inbox:manage
- description: See your balance, strikes and settings, turn auto-recharge off, and fetch links for you to manage the account.
  flows: []
  scope: account:read
slug: hookpie-scopes
source_filename: hookpie-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://hookpie.com/oauth/scopes.json\ndocs: https://hookpie.com/.well-known/api-onboarding\nauthorization_server: https://hookpie.com/.well-known/oauth-authorization-server\nnote: Scopes and descriptions read from the published scopes document (HTTP 200, 2026-12-18), linked from apis.json as X-OAuthScopes-JSON; they match scopes_supported in the RFC 8414 metadata. The OpenAPI declares only bearer auth. \"API keys are not scoped.\" A token missing a scope answers insufficient_scope with required_scope (https://hookpie.com/problems/).\nscopes:\n- name: inbox:read\n  description: List your Hookpie inboxes and read, wait for and acknowledge the webhooks they captured.\n- name: inbox:manage\n  description: Create, change, relay and delete inboxes. Events beyond the free allowance spend your prepaid balance.\n- name: account:read\n  description: See your balance, strikes and settings, turn auto-recharge off, and fetch links for\
  \ you to manage the account.\n"
source_yaml_url: https://artifacts.apis.io/hookpie/scopes/hookpie-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Webhook
- AI Agents
- MCP
- Event Inbox
- Developer Tools
- Pay-as-you-go
token_bound: false
token_urls: []
---
