---
api_specs:
- filename: truist-financial-accounts-api-openapi.yml
  format: yaml
  label: Truist Financial Accounts API
  slug: truist-financial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-accounts-api-openapi.yml
- filename: truist-financial-commercial-accounts-api-openapi.yml
  format: yaml
  label: Truist Financial Commercial Accounts API
  slug: truist-financial-commercial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-commercial-accounts-api-openapi.yml
- filename: truist-financial-commercial-transactions-api-openapi.yml
  format: yaml
  label: Truist Financial Commercial Transactions API
  slug: truist-financial-commercial-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-commercial-transactions-api-openapi.yml
- filename: truist-financial-transactions-api-openapi.yml
  format: yaml
  label: Truist Financial Transactions API
  slug: truist-financial-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-transactions-api-openapi.yml
- filename: bbandt-corp-commercial-account-balance-api-openapi.yml
  format: yaml
  label: Truist Commercial Account Balance API
  slug: truist-commercial-account-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-commercial-account-balance-api-openapi.yml
- filename: bbandt-corp-credit-transfers-account-list-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Account List API
  slug: truist-credit-transfers-account-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-account-list-api-openapi.yml
- filename: bbandt-corp-credit-transfers-acknowledge-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Acknowledge API
  slug: truist-credit-transfers-acknowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-acknowledge-api-openapi.yml
- filename: bbandt-corp-credit-transfers-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers API
  slug: truist-credit-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-api-openapi.yml
- filename: bbandt-corp-credit-transfers-approval-reject-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Approval/Reject API
  slug: truist-credit-transfers-approval-reject-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-approval-reject-api-openapi.yml
- filename: bbandt-corp-event-notification-subscriptions-api-openapi.yml
  format: yaml
  label: Truist Event Notification Subscriptions API
  slug: truist-event-notification-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-event-notification-subscriptions-api-openapi.yml
- filename: bbandt-corp-event-notifications-api-openapi.yml
  format: yaml
  label: Truist Event Notifications API
  slug: truist-event-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-event-notifications-api-openapi.yml
- filename: bbandt-corp-location-information-api-openapi.yml
  format: yaml
  label: Truist Location Information API
  slug: truist-location-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-location-information-api-openapi.yml
- filename: bbandt-corp-money-movement-api-openapi.yml
  format: yaml
  label: Truist Money Movement API
  slug: truist-money-movement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-money-movement-api-openapi.yml
- filename: bbandt-corp-oauth-2-0-api-openapi.yml
  format: yaml
  label: Truist OAuth 2.0 API
  slug: truist-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-oauth-2-0-api-openapi.yml
- filename: bbandt-corp-personal-information-api-openapi.yml
  format: yaml
  label: Truist Personal Information API
  slug: truist-personal-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-personal-information-api-openapi.yml
- filename: bbandt-corp-recipients-api-openapi.yml
  format: yaml
  label: Truist Recipients API
  slug: truist-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-recipients-api-openapi.yml
- filename: bbandt-corp-user-consent-api-openapi.yml
  format: yaml
  label: Truist User Consent API
  slug: truist-user-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-user-consent-api-openapi.yml
authorization_urls:
- https://api.truist.com/oauth2/authorize
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Truist Financial Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Truist Financial publishes 4 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Truist Financial API on a user''s behalf.


  Tokens are issued from https://api.truist.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Truist Financial
provider_slug: truist-financial
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://api.truist.com/oauth2/token
  name: OAuth2
  source: openapi/truist-commercial-account-transactions-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://api.truist.com/oauth2/token
  name: OAuth2
  source: openapi/truist-commercial-accounts-openapi.yml
- flows:
  - authorizationUrl: https://api.truist.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.truist.com/oauth2/token
  name: OAuth2
  source: openapi/truist-personal-small-business-accounts-openapi.yml
- flows:
  - authorizationUrl: https://api.truist.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.truist.com/oauth2/token
  name: OAuth2
  source: openapi/truist-personal-small-business-transactions-openapi.yml
scope_count: 4
scope_names:
- accounts:read
- commercial.accounts:read
- commercial.transactions:read
- transactions:read
scopes:
- description: Read access to account information
  flows:
  - authorizationCode
  scope: accounts:read
- description: Read access to commercial account information
  flows:
  - clientCredentials
  scope: commercial.accounts:read
- description: Read access to commercial transaction data
  flows:
  - clientCredentials
  scope: commercial.transactions:read
- description: Read access to transaction data
  flows:
  - authorizationCode
  scope: transactions:read
slug: truist-financial-scopes
source_filename: truist-financial-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/truist-commercial-account-transactions-openapi.yml, openapi/truist-commercial-accounts-openapi.yml,\n  openapi/truist-personal-small-business-accounts-openapi.yml, openapi/truist-personal-small-business-transactions-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/truist-commercial-account-transactions-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.truist.com/oauth2/token\n- name: OAuth2\n  source: openapi/truist-commercial-accounts-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.truist.com/oauth2/token\n- name: OAuth2\n  source: openapi/truist-personal-small-business-accounts-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.truist.com/oauth2/authorize\n    tokenUrl: https://api.truist.com/oauth2/token\n- name: OAuth2\n  source: openapi/truist-personal-small-business-transactions-openapi.yml\n  flows:\n  - flow:\
  \ authorizationCode\n    authorizationUrl: https://api.truist.com/oauth2/authorize\n    tokenUrl: https://api.truist.com/oauth2/token\nscopes:\n- scope: accounts:read\n  description: Read access to account information\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/truist-personal-small-business-accounts-openapi.yml\n- scope: commercial.accounts:read\n  description: Read access to commercial account information\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/truist-commercial-accounts-openapi.yml\n- scope: commercial.transactions:read\n  description: Read access to commercial transaction data\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/truist-commercial-account-transactions-openapi.yml\n- scope: transactions:read\n  description: Read access to transaction data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/truist-personal-small-business-transactions-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/truist-financial/scopes/truist-financial-scopes.yml
summary_line: 4 scopes · clientCredentials/authorizationCode
tags:
- Banking
- Financial Services
- Open Banking
- Commercial Banking
- Consumer Banking
- Payments
- Account
- Transaction
- Fortune 500
- Truist
- BB&T
token_bound: false
token_urls:
- https://api.truist.com/oauth2/token
---
