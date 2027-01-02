---
api_specs:
- filename: take-app-categories-api-openapi.yml
  format: yaml
  label: Take App Categories API
  slug: take-app-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-categories-api-openapi.yml
- filename: take-app-customers-api-openapi.yml
  format: yaml
  label: Take App Customers API
  slug: take-app-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-customers-api-openapi.yml
- filename: take-app-inventory-api-openapi.yml
  format: yaml
  label: Take App Inventory API
  slug: take-app-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-inventory-api-openapi.yml
- filename: take-app-me-api-openapi.yml
  format: yaml
  label: Take App Me API
  slug: take-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-me-api-openapi.yml
- filename: take-app-message-templates-api-openapi.yml
  format: yaml
  label: Take App Message templates API
  slug: take-app-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-message-templates-api-openapi.yml
- filename: take-app-messages-api-openapi.yml
  format: yaml
  label: Take App Messages API
  slug: take-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-messages-api-openapi.yml
- filename: take-app-orders-api-openapi.yml
  format: yaml
  label: Take App Orders API
  slug: take-app-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-orders-api-openapi.yml
- filename: take-app-products-api-openapi.yml
  format: yaml
  label: Take App Products API
  slug: take-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-products-api-openapi.yml
authorization_urls: []
description: ''
docs: https://platform.take.app/mcp/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Take App Scopes
name_suffix: OAuth Scopes
note: Granular tool permissions will come later (per docs). The REST Merchant API uses a bearer token with no published scopes.
oauth_evidence: true
overview: 'Take App publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Take App API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Take App
provider_slug: take-app
schemes: []
scope_count: 1
scope_names:
- all
scopes:
- description: Full access to read and manage products, orders, customers, and inventory, and to send messages. Includes token refresh for up to one year from approval.
  flows: []
  scope: all
slug: take-app-scopes
source_filename: take-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://platform.take.app/mcp/authentication\ndocs: https://platform.take.app/mcp/authentication\napplies_to: MCP server OAuth 2.1 (https://take.app/api/mcp)\nscopes:\n- name: all\n  description: Full access to read and manage products, orders, customers, and inventory, and to send messages.\n    Includes token refresh for up to one year from approval.\n  evidence: 'https://take.app/.well-known/oauth-authorization-server (scopes_supported: [\"all\"])'\nnote: Granular tool permissions will come later (per docs). The REST Merchant API uses a bearer token with no published\n  scopes.\n"
source_yaml_url: https://artifacts.apis.io/take-app/scopes/take-app-scopes.yml
summary_line: 1 scope
tags:
- Company
- Commerce
- WhatsApp
- Online Store
- Order
- Payments
- Point-of-Sale
- MCP
token_bound: false
token_urls: []
---
