---
api_specs:
- filename: ozforex-com-au-payments-api-openapi.yml
  format: yaml
  label: OFX Payments API
  slug: payments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-payments-api-openapi.yml
- filename: ozforex-com-au-users-api-openapi.yml
  format: yaml
  label: OFX Users API
  slug: users
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-users-api-openapi.yml
- filename: ozforex-com-au-rates-api-openapi.yml
  format: yaml
  label: OFX Rates API
  slug: rates
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-rates-api-openapi.yml
- filename: ozforex-com-au-account-access-api-openapi.yml
  format: yaml
  label: OFX Account Access API
  slug: ozforex-com-au-account-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-account-access-api-openapi.yml
- filename: ozforex-com-au-accounts-api-openapi.yml
  format: yaml
  label: OFX Accounts API
  slug: ozforex-com-au-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-accounts-api-openapi.yml
- filename: ozforex-com-au-balances-api-openapi.yml
  format: yaml
  label: OFX Balances API
  slug: ozforex-com-au-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-balances-api-openapi.yml
- filename: ozforex-com-au-bank-accounts-api-openapi.yml
  format: yaml
  label: OFX Bank Accounts API
  slug: ozforex-com-au-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-bank-accounts-api-openapi.yml
- filename: ozforex-com-au-beneficiaries-api-openapi.yml
  format: yaml
  label: OFX Beneficiaries API
  slug: ozforex-com-au-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-beneficiaries-api-openapi.yml
- filename: ozforex-com-au-conversions-api-openapi.yml
  format: yaml
  label: OFX Conversions API
  slug: ozforex-com-au-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-conversions-api-openapi.yml
- filename: ozforex-com-au-deals-api-openapi.yml
  format: yaml
  label: OFX Deals API
  slug: ozforex-com-au-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-deals-api-openapi.yml
- filename: ozforex-com-au-events-api-openapi.yml
  format: yaml
  label: OFX Events API
  slug: ozforex-com-au-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-events-api-openapi.yml
- filename: ozforex-com-au-payment-batches-api-openapi.yml
  format: yaml
  label: OFX Payment Batches API
  slug: ozforex-com-au-payment-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-payment-batches-api-openapi.yml
- filename: ozforex-com-au-quotes-api-openapi.yml
  format: yaml
  label: OFX Quotes API
  slug: ozforex-com-au-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-quotes-api-openapi.yml
- filename: ozforex-com-au-reference-api-openapi.yml
  format: yaml
  label: OFX Reference API
  slug: ozforex-com-au-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-reference-api-openapi.yml
- filename: ozforex-com-au-subscriptions-api-openapi.yml
  format: yaml
  label: OFX Subscriptions API
  slug: ozforex-com-au-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-subscriptions-api-openapi.yml
- filename: ozforex-com-au-transactions-api-openapi.yml
  format: yaml
  label: OFX Transactions API
  slug: ozforex-com-au-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-transactions-api-openapi.yml
- filename: ozforex-com-au-virtual-accounts-api-openapi.yml
  format: yaml
  label: OFX Virtual Accounts API
  slug: ozforex-com-au-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-virtual-accounts-api-openapi.yml
- filename: ozforex-com-au-wallets-api-openapi.yml
  format: yaml
  label: OFX Wallets API
  slug: ozforex-com-au-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-wallets-api-openapi.yml
authorization_urls:
- https://sandbox.api.ofx.com/v1/oauth/authorize
description: ''
docs: https://api-docs.ofx.com/docs/payments-api/c338b3f76411d-introduction
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: OFX Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'OFX publishes 8 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the OFX API on a user''s behalf.


  Tokens are issued from https://sandbox.api.ofx.com/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OFX
provider_slug: ozforex-com-au
schemes:
- description: TPP client credential authorisation flow with the ASPSP
  flows:
  - flow: clientCredentials
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: TPPOAuth2Security
  source: openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml
- description: OAuth flow, it is required when the PSU needs to perform SCA with the ASPSP when a TPP wants to access an ASPSP resource owned by the PSU
  flows:
  - authorizationUrl: https://sandbox.api.ofx.com/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: PSUOAuth2Security
  source: openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://sandbox.api.dev.ofx.com/v1/oauth/token
  name: OAuth2
  source: openapi/ozforex-com-au-batch-payments-api-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: oauth2
  source: openapi/ozforex-com-au-payments-api-openapi.yml
- description: TPP client credential authorisation flow with the ASPSP
  flows:
  - flow: clientCredentials
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: TPPOAuth2Security
  source: openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml
- description: OAuth flow
  flows:
  - authorizationUrl: https://sandbox.api.ofx.com/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: PSUOAuth2Security
  source: openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: oauth2
  source: openapi/ozforex-com-au-rates-api-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: oauth2
  source: openapi/ozforex-com-au-users-api-openapi.yml
- flows:
  - authorizationUrl: https://sandbox.api.ofx.com/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token
  name: 3-legged
  source: openapi/ozforex-com-au-users-api-openapi.yml
scope_count: 8
scope_names:
- accounts
- batchpayments
- ofxrates
- payments
- pisp
- reference
- users
- business
scopes:
- description: Ability to read Accounts information
  flows:
  - authorizationCode
  - clientCredentials
  scope: accounts
- description: All operations
  flows:
  - clientCredentials
  scope: batchpayments
- description: Manage ofxrates API access
  flows:
  - clientCredentials
  scope: ofxrates
- description: Manage Payments in your account
  flows:
  - clientCredentials
  scope: payments
- description: Ability to initiate payment
  flows:
  - authorizationCode
  - clientCredentials
  scope: pisp
- description: ''
  flows: []
  scope: reference
- description: Manager users API access
  flows:
  - authorizationCode
  - clientCredentials
  scope: users
- description: Scope used for the OFX NCP business APIs (authorization code grant against beta.api.ofx.com).
  flows:
  - authorizationCode
  scope: business
slug: ozforex-com-au-scopes
source_filename: ozforex-com-au-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://api-docs.ofx.com/docs/ofx-ncp-apis/mglx0acynko37-o-auth-2-0-setup-guide\nschemes:\n- name: TPPOAuth2Security\n  source: openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n  description: TPP client credential authorisation flow with the ASPSP\n- name: PSUOAuth2Security\n  source: openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://sandbox.api.ofx.com/v1/oauth/authorize\n    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n  description: OAuth flow, it is required when the PSU needs to perform SCA with the ASPSP when a TPP wants to access an ASPSP resource owned by the PSU\n- name: OAuth2\n  source: openapi/ozforex-com-au-batch-payments-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://sandbox.api.dev.ofx.com/v1/oauth/token\n\
  - name: oauth2\n  source: openapi/ozforex-com-au-payments-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n- name: TPPOAuth2Security\n  source: openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n  description: TPP client credential authorisation flow with the ASPSP\n- name: PSUOAuth2Security\n  source: openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://sandbox.api.ofx.com/v1/oauth/authorize\n    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n  description: OAuth flow\n- name: oauth2\n  source: openapi/ozforex-com-au-rates-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n- name: oauth2\n  source: openapi/ozforex-com-au-users-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n\
  \    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\n- name: 3-legged\n  source: openapi/ozforex-com-au-users-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://sandbox.api.ofx.com/v1/oauth/authorize\n    tokenUrl: https://sandbox.api.ofx.com/v1/oauth/token\nscopes:\n- scope: accounts\n  description: Ability to read Accounts information\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml\n- scope: batchpayments\n  description: All operations\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ozforex-com-au-batch-payments-api-openapi.yml\n- scope: ofxrates\n  description: Manage ofxrates API access\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ozforex-com-au-rates-api-openapi.yml\n- scope: payments\n  description: Manage Payments in your account\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ozforex-com-au-payments-api-openapi.yml\n\
  - scope: pisp\n  description: Ability to initiate payment\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml\n- scope: reference\n  sources:\n  - openapi/ozforex-com-au-payments-api-openapi.yml\n- scope: users\n  description: Manager users API access\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/ozforex-com-au-users-api-openapi.yml\n  note: 'Docs: \"To access the Users API, when generating a token, make sure to use the scope \"payments+users\".\"'\n- description: Scope used for the OFX NCP business APIs (authorization code grant against beta.api.ofx.com).\n  evidence: Add `Scope = business`and `Grant type = Authorization Code`\n  scope: business\n  flows:\n  - authorizationCode\n  sources:\n  - https://api-docs.ofx.com/docs/ofx-ncp-apis/mglx0acynko37-o-auth-2-0-setup-guide\nderived_from: openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml, openapi/ozforex-com-au-batch-payments-api-openapi.yml,\
  \ openapi/ozforex-com-au-payments-api-openapi.yml, openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml, openapi/ozforex-com-au-rates-api-openapi.yml, openapi/ozforex-com-au-users-api-openapi.yml\ndocs: https://api-docs.ofx.com/docs/payments-api/c338b3f76411d-introduction\n"
source_yaml_url: https://artifacts.apis.io/ozforex-com-au/scopes/ozforex-com-au-scopes.yml
summary_line: 8 scopes · clientCredentials/authorizationCode
tags:
- Company
- Payments
- Foreign Exchange
- International Payments
- Money Transfer
- Currency Rates
- Open Banking
- Financial Services
- Fintech
token_bound: false
token_urls:
- https://sandbox.api.ofx.com/v1/oauth/token
- https://sandbox.api.dev.ofx.com/v1/oauth/token
---
