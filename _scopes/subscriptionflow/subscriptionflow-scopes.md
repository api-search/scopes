---
api_specs:
- filename: subscriptionflow-app-entitlements-api-openapi.yml
  format: yaml
  label: SubscriptionFlow App Entitlements API
  slug: subscriptionflow-app-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-app-entitlements-api-openapi.yml
- filename: subscriptionflow-app-purchases-api-openapi.yml
  format: yaml
  label: SubscriptionFlow App Purchases API
  slug: subscriptionflow-app-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-app-purchases-api-openapi.yml
- filename: subscriptionflow-contacts-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Contacts API
  slug: subscriptionflow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-contacts-api-openapi.yml
- filename: subscriptionflow-creditnotes-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Credit Notes API
  slug: subscriptionflow-creditnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-creditnotes-api-openapi.yml
- filename: subscriptionflow-customers-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Customers API
  slug: subscriptionflow-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-customers-api-openapi.yml
- filename: subscriptionflow-entitlements-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Entitlements API
  slug: subscriptionflow-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-entitlements-api-openapi.yml
- filename: subscriptionflow-invoices-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Invoices API
  slug: subscriptionflow-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-invoices-api-openapi.yml
- filename: subscriptionflow-planprice-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Plan Price API
  slug: subscriptionflow-planprice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-planprice-api-openapi.yml
- filename: subscriptionflow-plans-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Plans API
  slug: subscriptionflow-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-plans-api-openapi.yml
- filename: subscriptionflow-products-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Products API
  slug: subscriptionflow-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-products-api-openapi.yml
- filename: subscriptionflow-subscriptions-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Subscriptions API
  slug: subscriptionflow-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-subscriptions-api-openapi.yml
- filename: subscriptionflow-token-management-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Token Management API
  slug: subscriptionflow-token-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-token-management-api-openapi.yml
- filename: subscriptionflow-transactions-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Transactions API
  slug: subscriptionflow-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-transactions-api-openapi.yml
- filename: subscriptionflow-usages-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Usages API
  slug: subscriptionflow-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-usages-api-openapi.yml
- filename: subscriptionflow-users-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Users API
  slug: subscriptionflow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-users-api-openapi.yml
- filename: subscriptionflow-payment-method-api-openapi.yml
  format: yaml
  label: SubscriptionFlow Payment Method API
  slug: subscriptionflow-payment-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subscriptionflow/openapi/subscriptionflow-payment-method-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: SubscriptionFlow Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SubscriptionFlow publishes 7 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SubscriptionFlow API on a user''s behalf.


  Tokens are issued from https://demo.subscriptionflow.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SubscriptionFlow
provider_slug: subscriptionflow
schemes:
- description: 'SubscriptionFlow REST API client (Laravel Passport), client-credentials grant. The token must carry the

    `access-global-api` scope. Send as `Authorization: Bearer <access_token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://demo.subscriptionflow.com/oauth/token
  name: backendOAuth
  source: openapi/subscriptionflow-mobile-stores-openapi.yml
- description: SubscriptionFlow passport oauth2 security.
  flows:
  - flow: clientCredentials
    tokenUrl: http://dev.subscriptionflow.com/oauth/token
  name: passport
  source: openapi/subscriptionflow-openapi.yml
scope_count: 7
scope_names:
- access-global-api
- mcp:staff.read
- mcp:staff.write
- mcp:portal.read
- mcp:portal.write
- mcp:public.read
- mcp:central.read
scopes:
- description: Access SubscriptionFlow API
  flows:
  - clientCredentials
  scope: access-global-api
- description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.
  flows: []
  scope: mcp:staff.read
- description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.
  flows: []
  scope: mcp:staff.write
- description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.
  flows: []
  scope: mcp:portal.read
- description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.
  flows: []
  scope: mcp:portal.write
- description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.
  flows: []
  scope: mcp:public.read
- description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.
  flows: []
  scope: mcp:central.read
slug: subscriptionflow-scopes
source_filename: subscriptionflow-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/subscriptionflow-mobile-stores-openapi.yml\n- openapi/subscriptionflow-openapi.yml\n- https://mcp.subscriptionflow.com/.well-known/oauth-protected-resource\nschemes:\n- name: backendOAuth\n  source: openapi/subscriptionflow-mobile-stores-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://demo.subscriptionflow.com/oauth/token\n  description: 'SubscriptionFlow REST API client (Laravel Passport), client-credentials grant. The token must carry the\n\n    `access-global-api` scope. Send as `Authorization: Bearer <access_token>`.'\n- name: passport\n  source: openapi/subscriptionflow-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: http://dev.subscriptionflow.com/oauth/token\n  description: SubscriptionFlow passport oauth2 security.\nscopes:\n- scope: access-global-api\n  description: Access SubscriptionFlow API\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/subscriptionflow-mobile-stores-openapi.yml\n\
  - scope: mcp:staff.read\n  description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.\n  surface: mcp\n  sources:\n  - https://mcp.subscriptionflow.com/.well-known/oauth-protected-resource\n- scope: mcp:staff.write\n  description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.\n  surface: mcp\n  sources:\n  - https://mcp.subscriptionflow.com/.well-known/oauth-protected-resource\n- scope: mcp:portal.read\n  description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.\n  surface: mcp\n  sources:\n  - https://mcp.subscriptionflow.com/.well-known/oauth-protected-resource\n- scope: mcp:portal.write\n  description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.\n  surface: mcp\n  sources:\n  - https://mcp.subscriptionflow.com/.well-known/oauth-protected-resource\n\
  - scope: mcp:public.read\n  description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.\n  surface: mcp\n  sources:\n  - https://mcp.subscriptionflow.com/.well-known/oauth-protected-resource\n- scope: mcp:central.read\n  description: Advertised in scopes_supported of the MCP connector protected-resource metadata; no per-scope description is published.\n  surface: mcp\n  sources:\n  - https://mcp.subscriptionflow.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/subscriptionflow/scopes/subscriptionflow-scopes.yml
summary_line: 7 scopes · clientCredentials
tags:
- Company
- Subscription Management
- Recurring Billing
- Usage-Based Billing
- Invoicing
- Payments
- Entitlements
- Software-as-a-Service
token_bound: false
token_urls:
- https://demo.subscriptionflow.com/oauth/token
- http://dev.subscriptionflow.com/oauth/token
---
