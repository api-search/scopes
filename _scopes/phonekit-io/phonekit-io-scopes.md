---
api_specs:
- filename: phonekit-io-allowance-api-openapi.yml
  format: yaml
  label: Phonekit Allowance API
  slug: phonekit-io-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-allowance-api-openapi.yml
- filename: phonekit-io-deliveries-api-openapi.yml
  format: yaml
  label: Phonekit Deliveries API
  slug: phonekit-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-deliveries-api-openapi.yml
- filename: phonekit-io-inventory-api-openapi.yml
  format: yaml
  label: Phonekit Inventory API
  slug: phonekit-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-inventory-api-openapi.yml
- filename: phonekit-io-me-api-openapi.yml
  format: yaml
  label: Phonekit Me API
  slug: phonekit-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-me-api-openapi.yml
- filename: phonekit-io-members-api-openapi.yml
  format: yaml
  label: Phonekit Members API
  slug: phonekit-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-members-api-openapi.yml
- filename: phonekit-io-messages-api-openapi.yml
  format: yaml
  label: Phonekit Messages API
  slug: phonekit-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-messages-api-openapi.yml
- filename: phonekit-io-number-types-api-openapi.yml
  format: yaml
  label: Phonekit Number Types API
  slug: phonekit-io-number-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-number-types-api-openapi.yml
- filename: phonekit-io-numbers-api-openapi.yml
  format: yaml
  label: Phonekit Numbers API
  slug: phonekit-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-numbers-api-openapi.yml
- filename: phonekit-io-operations-api-openapi.yml
  format: yaml
  label: Phonekit Operations API
  slug: phonekit-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-operations-api-openapi.yml
- filename: phonekit-io-product-numbers-api-openapi.yml
  format: yaml
  label: Phonekit Product Numbers API
  slug: phonekit-io-product-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-product-numbers-api-openapi.yml
- filename: phonekit-io-sent-messages-api-openapi.yml
  format: yaml
  label: Phonekit Sent Messages API
  slug: phonekit-io-sent-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-sent-messages-api-openapi.yml
- filename: phonekit-io-webhooks-api-openapi.yml
  format: yaml
  label: Phonekit Webhooks API
  slug: phonekit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.phonekit.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Phonekit Scopes
name_suffix: OAuth Scopes
note: The same permission names apply to API keys (chosen in Settings → Automation) and to OAuth MCP connections.
oauth_evidence: true
overview: 'Phonekit publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Phonekit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Phonekit
provider_slug: phonekit-io
schemes: []
scope_count: 6
scope_names:
- messages:read
- messages:send
- numbers:manage
- webhooks:manage
- diagnostics:read
- offline_access
scopes:
- description: Read authorized lines and retained or fresh receipts on granted lines.
  flows: []
  scope: messages:read
- description: Send texts from selected lines inside the closed loop and manage outside numbers; implied by no other permission.
  flows: []
  scope: messages:send
- description: Inventory
  flows: []
  scope: numbers:manage
- description: Selected-line webhook subscriptions and failed-delivery retry.
  flows: []
  scope: webhooks:manage
- description: Sanitized delivery status and attempts.
  flows: []
  scope: diagnostics:read
- description: Refresh tokens for OAuth connections (listed in authorization server metadata).
  flows: []
  scope: offline_access
slug: phonekit-io-scopes
source_filename: phonekit-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: searched

  source:

  - https://www.phonekit.io/.well-known/oauth-authorization-server

  - https://www.phonekit.io/docs/api

  - https://www.phonekit.io/docs/mcp

  docs: https://www.phonekit.io/docs/mcp

  note: The same permission names apply to API keys (chosen in Settings → Automation) and to OAuth MCP connections.

  scopes:

  - {name: ''messages:read'', description: Read authorized lines and retained or fresh receipts on granted lines.}

  - {name: ''messages:send'', description: Send texts from selected lines inside the closed loop and manage outside numbers; implied by no other permission.}

  - {name: ''numbers:manage'', description: Inventory, idempotent acquisition, configuration, release, allowance, members and operation inspection.}

  - {name: ''webhooks:manage'', description: Selected-line webhook subscriptions and failed-delivery retry.}

  - {name: ''diagnostics:read'', description: Sanitized delivery status and attempts.}

  - {name: offline_access, description: Refresh tokens for OAuth connections (listed in authorization server metadata).}

  '
source_yaml_url: https://artifacts.apis.io/phonekit-io/scopes/phonekit-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- SMS
- Phone Numbers
- Testing
- Two-Factor Authentication
- Verification Codes
- MCP
- Agents
- Webhook
token_bound: false
token_urls: []
---
