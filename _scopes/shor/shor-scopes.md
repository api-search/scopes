---
api_specs:
- filename: shor-attachments-api-openapi.yml
  format: yaml
  label: Shor Attachments API
  slug: shor-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-attachments-api-openapi.yml
- filename: shor-attention-items-api-openapi.yml
  format: yaml
  label: Shor Attention Items API
  slug: shor-attention-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-attention-items-api-openapi.yml
- filename: shor-balances-api-openapi.yml
  format: yaml
  label: Shor Balances API
  slug: shor-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-balances-api-openapi.yml
- filename: shor-business-api-openapi.yml
  format: yaml
  label: Shor Business API
  slug: shor-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-business-api-openapi.yml
- filename: shor-contracts-api-openapi.yml
  format: yaml
  label: Shor Contracts API
  slug: shor-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-contracts-api-openapi.yml
- filename: shor-countries-api-openapi.yml
  format: yaml
  label: Shor Countries API
  slug: shor-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-countries-api-openapi.yml
- filename: shor-country-api-openapi.yml
  format: yaml
  label: Shor Country API
  slug: shor-country-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-country-api-openapi.yml
- filename: shor-coverage-api-openapi.yml
  format: yaml
  label: Shor Coverage API
  slug: shor-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-coverage-api-openapi.yml
- filename: shor-entities-api-openapi.yml
  format: yaml
  label: Shor Entities API
  slug: shor-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-entities-api-openapi.yml
- filename: shor-estimates-api-openapi.yml
  format: yaml
  label: Shor Estimates API
  slug: shor-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-estimates-api-openapi.yml
- filename: shor-exchange-rate-api-openapi.yml
  format: yaml
  label: Shor Exchange Rate API
  slug: shor-exchange-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-exchange-rate-api-openapi.yml
- filename: shor-milestones-api-openapi.yml
  format: yaml
  label: Shor Milestones API
  slug: shor-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-milestones-api-openapi.yml
- filename: shor-payment-requests-api-openapi.yml
  format: yaml
  label: Shor Payment Requests API
  slug: shor-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-payment-requests-api-openapi.yml
- filename: shor-payments-api-openapi.yml
  format: yaml
  label: Shor Payments API
  slug: shor-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-payments-api-openapi.yml
- filename: shor-search-api-openapi.yml
  format: yaml
  label: Shor Search API
  slug: shor-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-search-api-openapi.yml
- filename: shor-talent-api-openapi.yml
  format: yaml
  label: Shor Talent API
  slug: shor-talent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-talent-api-openapi.yml
- filename: shor-tax-forms-api-openapi.yml
  format: yaml
  label: Shor Tax Forms API
  slug: shor-tax-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-tax-forms-api-openapi.yml
- filename: shor-timesheets-api-openapi.yml
  format: yaml
  label: Shor Timesheets API
  slug: shor-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-timesheets-api-openapi.yml
- filename: shor-transactions-api-openapi.yml
  format: yaml
  label: Shor Transactions API
  slug: shor-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-transactions-api-openapi.yml
- filename: shor-upcoming-payments-api-openapi.yml
  format: yaml
  label: Shor Upcoming Payments API
  slug: shor-upcoming-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-upcoming-payments-api-openapi.yml
- filename: shor-workers-api-openapi.yml
  format: yaml
  label: Shor Workers API
  slug: shor-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-workers-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.shorpay.com/developers/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Shor Scopes
name_suffix: OAuth Scopes
note: Shor permission scopes are attached to API keys and MCP connection grants; the OpenAPI declares only http bearer. The MCP OAuth protected-resource metadata advertises identity scopes only (openid, profile, email, offline_access).
oauth_evidence: true
overview: 'Shor publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Shor API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Shor
provider_slug: shor
schemes: []
scope_count: 12
scope_names:
- read
- contracts:write
- attachments:write
- contracts:send
- timesheets:write
- milestones:write
- payments:write
- employment:write
- openid
- profile
- email
- offline_access
scopes:
- description: Business, coverage, contracts with contractor emails and their documents, contract change requests, timesheets, milestones, payments, requests, workers, invoices, transactions, estimates and balances
  flows: []
  scope: read
- description: Create, copy, edit or delete an unsent draft, add draft milestones, submit, resubmit or cancel a contract change request
  flows: []
  scope: contracts:write
- description: Upload, attach and remove supporting payment PDFs (admin or member)
  flows: []
  scope: attachments:write
- description: Create a contractor agreement and email its invitation (admin only)
  flows: []
  scope: contracts:send
- description: Enter contractor hours, or approve or reject submitted timesheets
  flows: []
  scope: timesheets:write
- description: Approve or reject submitted milestones
  flows: []
  scope: milestones:write
- description: Schedule, initiate and manage eligible payments and resolve payment requests (admin only)
  flows: []
  scope: payments:write
- description: Change job details, manage amendments and handle offboarding (admin only)
  flows: []
  scope: employment:write
- description: OAuth identity scope advertised by https://mcp.shorpay.com/.well-known/oauth-protected-resource
  flows: []
  scope: openid
- description: OAuth identity scope advertised by https://mcp.shorpay.com/.well-known/oauth-protected-resource
  flows: []
  scope: profile
- description: OAuth identity scope advertised by https://mcp.shorpay.com/.well-known/oauth-protected-resource
  flows: []
  scope: email
- description: OAuth identity scope advertised by https://mcp.shorpay.com/.well-known/oauth-protected-resource
  flows: []
  scope: offline_access
slug: shor-scopes
source_filename: shor-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.shorpay.com/developers/authentication.md\ndocs: https://docs.shorpay.com/developers/authentication\nnote: Shor permission scopes are attached to API keys and MCP connection grants; the OpenAPI declares only http bearer. The MCP OAuth protected-resource metadata advertises identity scopes only (openid,\n  profile, email, offline_access).\nscopes:\n- name: read\n  description: Business, coverage, contracts with contractor emails and their documents, contract change requests, timesheets, milestones, payments, requests, workers, invoices, transactions, estimates\n    and balances\n  applies_to:\n  - api-key\n  - mcp-connection\n- name: contracts:write\n  description: Create, copy, edit or delete an unsent draft, add draft milestones, submit, resubmit or cancel a contract change request\n  applies_to:\n  - api-key\n  - mcp-connection\n- name: attachments:write\n  description: Upload, attach and remove supporting payment\
  \ PDFs (admin or member)\n  applies_to:\n  - api-key\n  - mcp-connection\n- name: contracts:send\n  description: Create a contractor agreement and email its invitation (admin only)\n  applies_to:\n  - api-key\n  - mcp-connection\n- name: timesheets:write\n  description: Enter contractor hours, or approve or reject submitted timesheets\n  applies_to:\n  - api-key\n  - mcp-connection\n- name: milestones:write\n  description: Approve or reject submitted milestones\n  applies_to:\n  - api-key\n  - mcp-connection\n- name: payments:write\n  description: Schedule, initiate and manage eligible payments and resolve payment requests (admin only)\n  applies_to:\n  - api-key\n  - mcp-connection\n- name: employment:write\n  description: Change job details, manage amendments and handle offboarding (admin only)\n  applies_to:\n  - api-key\n  - mcp-connection\n- name: openid\n  description: OAuth identity scope advertised by https://mcp.shorpay.com/.well-known/oauth-protected-resource\n  applies_to:\n\
  \  - mcp-oauth\n- name: profile\n  description: OAuth identity scope advertised by https://mcp.shorpay.com/.well-known/oauth-protected-resource\n  applies_to:\n  - mcp-oauth\n- name: email\n  description: OAuth identity scope advertised by https://mcp.shorpay.com/.well-known/oauth-protected-resource\n  applies_to:\n  - mcp-oauth\n- name: offline_access\n  description: OAuth identity scope advertised by https://mcp.shorpay.com/.well-known/oauth-protected-resource\n  applies_to:\n  - mcp-oauth\n"
source_yaml_url: https://artifacts.apis.io/shor/scopes/shor-scopes.yml
summary_line: 12 scopes
tags:
- Company
- Payroll
- Employer of Record
- Contractors
- Global Hiring
- Payments
- Human Resources
- MCP
token_bound: false
token_urls: []
---
