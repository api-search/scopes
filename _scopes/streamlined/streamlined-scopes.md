---
api_specs:
- filename: streamlined-customer-addresses-api-openapi.yml
  format: yaml
  label: Streamlined Customer addresses API
  slug: streamlined-customer-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-addresses-api-openapi.yml
- filename: streamlined-customer-applications-api-openapi.yml
  format: yaml
  label: Streamlined Customer applications API
  slug: streamlined-customer-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-applications-api-openapi.yml
- filename: streamlined-customer-files-api-openapi.yml
  format: yaml
  label: Streamlined Customer files API
  slug: streamlined-customer-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-files-api-openapi.yml
- filename: streamlined-customer-groups-api-openapi.yml
  format: yaml
  label: Streamlined Customer groups API
  slug: streamlined-customer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-groups-api-openapi.yml
- filename: streamlined-customers-api-openapi.yml
  format: yaml
  label: Streamlined Customers API
  slug: streamlined-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customers-api-openapi.yml
- filename: streamlined-deposit-links-api-openapi.yml
  format: yaml
  label: Streamlined Deposit links API
  slug: streamlined-deposit-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-deposit-links-api-openapi.yml
- filename: streamlined-invoices-api-openapi.yml
  format: yaml
  label: Streamlined Invoices API
  slug: streamlined-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-invoices-api-openapi.yml
- filename: streamlined-orders-api-openapi.yml
  format: yaml
  label: Streamlined Orders API
  slug: streamlined-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-orders-api-openapi.yml
- filename: streamlined-payouts-api-openapi.yml
  format: yaml
  label: Streamlined Payouts API
  slug: streamlined-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-payouts-api-openapi.yml
- filename: streamlined-products-api-openapi.yml
  format: yaml
  label: Streamlined Products API
  slug: streamlined-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-products-api-openapi.yml
- filename: streamlined-reports-api-openapi.yml
  format: yaml
  label: Streamlined Reports API
  slug: streamlined-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-reports-api-openapi.yml
- filename: streamlined-signup-api-openapi.yml
  format: yaml
  label: Streamlined Signup API
  slug: streamlined-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-signup-api-openapi.yml
- filename: streamlined-transactions-api-openapi.yml
  format: yaml
  label: Streamlined Transactions API
  slug: streamlined-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-transactions-api-openapi.yml
- filename: streamlined-webhooks-api-openapi.yml
  format: yaml
  label: Streamlined Webhooks API
  slug: streamlined-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.streamlinedpayments.com/guides/ai-assistant-access
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Streamlined Scopes
name_suffix: OAuth Scopes
note: Scopes come from scopes_supported in the protected-resource and authorization-server metadata; descriptions are the consent levels the docs describe.
oauth_evidence: true
overview: 'Streamlined publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Streamlined API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Streamlined
provider_slug: streamlined
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: 'Read only: everything in Look things up; cannot change anything in the account.'
  flows: []
  scope: read
- description: 'Read and write: make changes for you (create customers, issue invoices, record and apply payments, notes, QuickPay invites, deposit links). Offered only if the company allows it.'
  flows: []
  scope: write
slug: streamlined-scopes
source_filename: streamlined-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Streamlined OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://api.streamlinedpayments.com/.well-known/oauth-protected-resource\ndocs: https://docs.streamlinedpayments.com/guides/ai-assistant-access\nsurface: https://mcp.streamlinedpayments.com/mcp\nscopes:\n- name: read\n  description: 'Read only: everything in Look things up; cannot change anything in the account.'\n- name: write\n  description: 'Read and write: make changes for you (create customers, issue invoices, record and apply payments, notes, QuickPay invites, deposit links). Offered only if the company allows it.'\nnote: Scopes come from scopes_supported in the protected-resource and authorization-server metadata; descriptions are the consent levels the docs describe.\n"
source_yaml_url: https://artifacts.apis.io/streamlined/scopes/streamlined-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Payments
- B2B Payments
- Invoicing
- Accounts Receivable
- Order-to-Cash
- Reconciliation
- MCP
token_bound: false
token_urls: []
---
