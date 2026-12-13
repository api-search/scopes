---
api_specs:
- filename: concur-comments-api-openapi.yml
  format: yaml
  label: SAP Concur Comments API
  slug: concur-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-comments-api-openapi.yml
- filename: concur-expense-entries-api-openapi.yml
  format: yaml
  label: SAP Concur Expense Entries API
  slug: concur-expense-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-expense-entries-api-openapi.yml
- filename: concur-group-configurations-api-openapi.yml
  format: yaml
  label: SAP Concur Group Configurations API
  slug: concur-group-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-group-configurations-api-openapi.yml
- filename: concur-payment-batches-api-openapi.yml
  format: yaml
  label: SAP Concur Payment Batches API
  slug: concur-payment-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-payment-batches-api-openapi.yml
- filename: concur-quick-expenses-api-openapi.yml
  format: yaml
  label: SAP Concur Quick Expenses API
  slug: concur-quick-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-quick-expenses-api-openapi.yml
- filename: concur-receipt-images-api-openapi.yml
  format: yaml
  label: SAP Concur Receipt Images API
  slug: concur-receipt-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-receipt-images-api-openapi.yml
- filename: concur-reports-api-openapi.yml
  format: yaml
  label: SAP Concur Reports API
  slug: concur-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-reports-api-openapi.yml
- filename: concur-workflows-api-openapi.yml
  format: yaml
  label: SAP Concur Workflows API
  slug: concur-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-workflows-api-openapi.yml
- filename: concur-allocations-api-openapi.yml
  format: yaml
  label: SAP Concur Allocations API
  slug: concur-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-allocations-api-openapi.yml
- filename: concur-expense-reports-api-openapi.yml
  format: yaml
  label: SAP Concur Expense Reports API
  slug: concur-expense-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-expense-reports-api-openapi.yml
- filename: concur-expenses-api-openapi.yml
  format: yaml
  label: SAP Concur Expenses API
  slug: concur-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-expenses-api-openapi.yml
authorization_urls:
- https://us.api.concursolutions.com/oauth2/v0/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SAP Concur Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SAP Concur publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SAP Concur API on a user''s behalf.


  Tokens are issued from https://us.api.concursolutions.com/oauth2/v0/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SAP Concur
provider_slug: concur
schemes:
- flows:
  - authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize
    flow: authorizationCode
    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token
  name: OAuth2
  source: openapi/concur-allocations-api-openapi.yml
- flows:
  - authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize
    flow: authorizationCode
    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token
  name: OAuth2
  source: openapi/concur-expense-entries-api-openapi.yml
- flows:
  - authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize
    flow: authorizationCode
    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token
  name: OAuth2
  source: openapi/concur-expense-reports-api-openapi.yml
- flows:
  - authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize
    flow: authorizationCode
    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token
  name: OAuth2
  source: openapi/concur-group-configurations-api-openapi.yml
- flows:
  - authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize
    flow: authorizationCode
    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token
  name: OAuth2
  source: openapi/concur-payment-batches-api-openapi.yml
- flows:
  - authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize
    flow: authorizationCode
    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token
  name: OAuth2
  source: openapi/concur-quick-expenses-api-openapi.yml
- flows:
  - authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize
    flow: authorizationCode
    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token
  name: OAuth2
  source: openapi/concur-receipt-images-api-openapi.yml
scope_count: 3
scope_names:
- expense.report.delete
- expense.report.read
- expense.report.write
scopes:
- description: Delete expense reports
  flows:
  - authorizationCode
  scope: expense.report.delete
- description: Read expense reports
  flows:
  - authorizationCode
  scope: expense.report.read
- description: Create and modify expense reports
  flows:
  - authorizationCode
  scope: expense.report.write
slug: concur-scopes
source_filename: concur-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: derived\nsource: openapi/concur-allocations-api-openapi.yml, openapi/concur-expense-entries-api-openapi.yml,\n  openapi/concur-expense-reports-api-openapi.yml, openapi/concur-group-configurations-api-openapi.yml,\n  openapi/concur-payment-batches-api-openapi.yml, openapi/concur-quick-expenses-api-openapi.yml,\n  openapi/concur-receipt-images-api-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/concur-allocations-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize\n    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token\n- name: OAuth2\n  source: openapi/concur-expense-entries-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize\n    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token\n- name: OAuth2\n  source: openapi/concur-expense-reports-api-openapi.yml\n\
  \  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize\n    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token\n- name: OAuth2\n  source: openapi/concur-group-configurations-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize\n    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token\n- name: OAuth2\n  source: openapi/concur-payment-batches-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize\n    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token\n- name: OAuth2\n  source: openapi/concur-quick-expenses-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize\n    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token\n- name: OAuth2\n  source: openapi/concur-receipt-images-api-openapi.yml\n\
  \  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://us.api.concursolutions.com/oauth2/v0/authorize\n    tokenUrl: https://us.api.concursolutions.com/oauth2/v0/token\nscopes:\n- scope: expense.report.delete\n  description: Delete expense reports\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/concur-allocations-api-openapi.yml\n  - openapi/concur-expense-entries-api-openapi.yml\n  - openapi/concur-expense-reports-api-openapi.yml\n  - openapi/concur-group-configurations-api-openapi.yml\n  - openapi/concur-payment-batches-api-openapi.yml\n  - openapi/concur-quick-expenses-api-openapi.yml\n  - openapi/concur-receipt-images-api-openapi.yml\n- scope: expense.report.read\n  description: Read expense reports\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/concur-allocations-api-openapi.yml\n  - openapi/concur-expense-entries-api-openapi.yml\n  - openapi/concur-expense-reports-api-openapi.yml\n  - openapi/concur-group-configurations-api-openapi.yml\n  - openapi/concur-payment-batches-api-openapi.yml\n\
  \  - openapi/concur-quick-expenses-api-openapi.yml\n  - openapi/concur-receipt-images-api-openapi.yml\n- scope: expense.report.write\n  description: Create and modify expense reports\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/concur-allocations-api-openapi.yml\n  - openapi/concur-expense-entries-api-openapi.yml\n  - openapi/concur-expense-reports-api-openapi.yml\n  - openapi/concur-group-configurations-api-openapi.yml\n  - openapi/concur-payment-batches-api-openapi.yml\n  - openapi/concur-quick-expenses-api-openapi.yml\n  - openapi/concur-receipt-images-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/concur/scopes/concur-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Expense Management
- Finance
- Invoices
- SAP
- Travel
- Business Travel
- Financial Services
- Invoice Management
- Travel Management
- Financial Management
- Receipts
- Reimbursement
- Reporting
token_bound: false
token_urls:
- https://us.api.concursolutions.com/oauth2/v0/token
---
