---
api_specs:
- filename: fin-authentication-api-openapi.yml
  format: yaml
  label: Fin.com Authentication API (Orchestration)
  slug: fin-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-authentication-api-openapi.yml
- filename: fin-balances-api-openapi.yml
  format: yaml
  label: Fin.com Balances API (Orchestration)
  slug: fin-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-balances-api-openapi.yml
- filename: fin-beneficiaries-api-openapi.yml
  format: yaml
  label: Fin.com Beneficiaries API (v4)
  slug: fin-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-beneficiaries-api-openapi.yml
- filename: fin-catalogue-api-openapi.yml
  format: yaml
  label: Fin.com Catalogue API (Orchestration)
  slug: fin-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-catalogue-api-openapi.yml
- filename: fin-customers-api-openapi.yml
  format: yaml
  label: Fin.com Customers API (v4)
  slug: fin-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-customers-api-openapi.yml
- filename: fin-transactions-api-openapi.yml
  format: yaml
  label: Fin.com Transactions API (Orchestration)
  slug: fin-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transactions-api-openapi.yml
- filename: fin-virtual-accounts-api-openapi.yml
  format: yaml
  label: Fin.com Virtual Accounts API (Orchestration)
  slug: fin-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-virtual-accounts-api-openapi.yml
- filename: fin-webhooks-api-openapi.yml
  format: yaml
  label: Fin.com Webhooks API (Orchestration)
  slug: fin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhooks-api-openapi.yml
- filename: fin-accounts-api-openapi.yml
  format: yaml
  label: Fin.com Accounts API (v4)
  slug: fin-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-accounts-api-openapi.yml
- filename: fin-audit-log-api-openapi.yml
  format: yaml
  label: Fin.com Audit log API (v4)
  slug: fin-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-audit-log-api-openapi.yml
- filename: fin-crypto-orchestration-api-openapi.yml
  format: yaml
  label: Fin.com Crypto Orchestration API
  slug: fin-crypto-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-crypto-orchestration-api-openapi.yml
- filename: fin-events-api-openapi.yml
  format: yaml
  label: Fin.com Events API (v4)
  slug: fin-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-events-api-openapi.yml
- filename: fin-fees-fx-rates-api-openapi.yml
  format: yaml
  label: Fin.com Fees & FX Rates API (Orchestration)
  slug: fin-fees-fx-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-fees-fx-rates-api-openapi.yml
- filename: fin-funding-wallets-and-withdrawals-api-openapi.yml
  format: yaml
  label: Fin.com Funding wallets and withdrawals API (v4)
  slug: fin-funding-wallets-and-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-funding-wallets-and-withdrawals-api-openapi.yml
- filename: fin-organisation-api-openapi.yml
  format: yaml
  label: Fin.com Organisation API (v4)
  slug: fin-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-organisation-api-openapi.yml
- filename: fin-requests-for-information-api-openapi.yml
  format: yaml
  label: Fin.com Requests for information API (v4)
  slug: fin-requests-for-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-requests-for-information-api-openapi.yml
- filename: fin-sandbox-money-api-openapi.yml
  format: yaml
  label: Fin.com Sandbox money API (v4)
  slug: fin-sandbox-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-sandbox-money-api-openapi.yml
- filename: fin-transfers-api-openapi.yml
  format: yaml
  label: Fin.com Transfers API (v4)
  slug: fin-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transfers-api-openapi.yml
- filename: fin-usdc-wallets-and-balances-api-openapi.yml
  format: yaml
  label: Fin.com USDC wallets and balances API (v4)
  slug: fin-usdc-wallets-and-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-usdc-wallets-and-balances-api-openapi.yml
- filename: fin-verification-api-openapi.yml
  format: yaml
  label: Fin.com Verification API (v4)
  slug: fin-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-verification-api-openapi.yml
- filename: fin-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Fin.com Webhook endpoints API (v4)
  slug: fin-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhook-endpoints-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.fin.com/get-started/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Fin.com Scopes
name_suffix: OAuth Scopes
note: Scopes attach to API keys, not OAuth tokens. A key has Full access (every scope) or is Restricted to the scopes ticked when it was made; a Restricted key missing a scope is refused with 403 and missing_scope. POST /v4/transfers/{id}/cancel accepts either money:write or money:withdraw. Version 4 API (docs.fin.com) only; the Orchestration API at developer.fin.com documents no scopes.
oauth_evidence: true
overview: 'Fin.com publishes 20 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fin.com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fin.com
provider_slug: fin
schemes: []
scope_count: 20
scope_names:
- organisation:read
- audit_log:read
- webhooks:read
- webhooks:write
- events:redeliver
- events:read
- customers:read
- customers:write
- customers:start_again
- customers:delete
- customers:answer
- customers:verify
- accounts:read
- accounts:write
- money:read
- beneficiaries:write
- money:write
- funding_wallets:write
- money:withdraw
- money:simulate
scopes:
- description: Check authentication; Get capabilities
  flows: []
  scope: organisation:read
- description: List audit log entries
  flows: []
  scope: audit_log:read
- description: List webhook endpoints; Get a webhook endpoint
  flows: []
  scope: webhooks:read
- description: Add a webhook endpoint; Change a webhook endpoint; Delete a webhook endpoint
  flows: []
  scope: webhooks:write
- description: Send a test event; Redeliver an endpoint's failed deliveries; Redeliver an event
  flows: []
  scope: events:redeliver
- description: List events; Get an event
  flows: []
  scope: events:read
- description: List customers; Get a customer; List a business's people; List requests for information; Get a request for information; Get the customer's verification; Get one of a business's people's verification; Get an item of a request for information
  flows: []
  scope: customers:read
- description: Add a customer; Change a customer; Make a link for a customer; Make a link for one of a business's people
  flows: []
  scope: customers:write
- description: Start a customer again
  flows: []
  scope: customers:start_again
- description: Delete a customer
  flows: []
  scope: customers:delete
- description: Start an item's answer; Add a file to an item's answer; Send an item's answer
  flows: []
  scope: customers:answer
- description: Send the customer's details; Send the customer's answers; Upload the customer's document; Submit the customer's verification; Send one of a business's people's details; Send one of a business's people's answers; Upload one of a business's people's document; Submit one of a business's people's verification; Upload a person's selfie; Add one of a business's people; Change one of a business's people; Remove one of a business's people
  flows: []
  scope: customers:verify
- description: List accounts; Get an account; List a customer's accounts
  flows: []
  scope: accounts:read
- description: Open a customer's account
  flows: []
  scope: accounts:write
- description: List transfers; Get a transfer; List a customer's beneficiaries; Get a beneficiary; Get a beneficiary by its ID; Get your USDC balance; Get a customer's USDC balance; List funding wallets; List a customer's collection accounts; Get a customer's collection account
  flows: []
  scope: money:read
- description: Add a beneficiary; Set a beneficiary's holder type or bank name; Remove a beneficiary
  flows: []
  scope: beneficiaries:write
- description: Send or move money; Cancel a transfer; Retry creating your wallet; Turn on a customer's deposit wallet; Tag a deposit; Open a customer's collection account; Change a collection account's network
  flows: []
  scope: money:write
- description: Add a funding wallet; Remove a funding wallet
  flows: []
  scope: funding_wallets:write
- description: Cancel a transfer; Withdraw USDC to a funding wallet
  flows: []
  scope: money:withdraw
- description: Get Fin's test funds; Simulate a USDC deposit; Simulate a deposit; Complete a transfer; Fail a transfer; Return a transfer
  flows: []
  scope: money:simulate
slug: fin-scopes
source_filename: fin-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Fin.com API key scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.fin.com/get-started/authentication.md\ndocs: https://docs.fin.com/get-started/authentication\nscheme: API key (Bearer), not OAuth 2.0\nnote: Scopes attach to API keys, not OAuth tokens. A key has Full access (every scope) or is Restricted to the scopes ticked when it was made; a Restricted key missing a scope is refused with 403 and missing_scope.\n  POST /v4/transfers/{id}/cancel accepts either money:write or money:withdraw. Version 4 API (docs.fin.com) only; the Orchestration API at developer.fin.com documents no scopes.\nscope_count: 20\nscopes:\n- name: organisation:read\n  description: Check authentication; Get capabilities\n  endpoints:\n  - GET /v4/organisation\n  - GET /v4/organisation/capabilities\n- name: audit_log:read\n  description: List audit log entries\n  endpoints:\n  - GET /v4/audit-log\n- name: webhooks:read\n  description: List webhook endpoints; Get a webhook endpoint\n\
  \  endpoints:\n  - GET /v4/webhook_endpoints\n  - GET /v4/webhook_endpoints/{id}\n- name: webhooks:write\n  description: Add a webhook endpoint; Change a webhook endpoint; Delete a webhook endpoint\n  endpoints:\n  - POST /v4/webhook_endpoints\n  - PATCH /v4/webhook_endpoints/{id}\n  - DELETE /v4/webhook_endpoints/{id}\n- name: events:redeliver\n  description: Send a test event; Redeliver an endpoint's failed deliveries; Redeliver an event\n  endpoints:\n  - POST /v4/webhook_endpoints/{id}/test\n  - POST /v4/webhook_endpoints/{id}/redeliver_failed\n  - POST /v4/events/{id}/redeliver\n- name: events:read\n  description: List events; Get an event\n  endpoints:\n  - GET /v4/events\n  - GET /v4/events/{id}\n- name: customers:read\n  description: List customers; Get a customer; List a business's people; List requests for information; Get a request for information; Get the customer's verification; Get one of a business's people's verification;\n    Get an item of a request for information\n\
  \  endpoints:\n  - GET /v4/customers\n  - GET /v4/customers/{id}\n  - GET /v4/customers/{id}/people\n  - GET /v4/requests_for_information\n  - GET /v4/requests_for_information/{id}\n  - GET /v4/customers/{id}/verification\n  - GET /v4/customers/{id}/people/{person_id}/verification\n  - GET /v4/requests_for_information/{id}/items/{position}\n- name: customers:write\n  description: Add a customer; Change a customer; Make a link for a customer; Make a link for one of a business's people\n  endpoints:\n  - POST /v4/customers\n  - PATCH /v4/customers/{id}\n  - POST /v4/customers/{id}/links\n  - POST /v4/customers/{id}/people/{person_id}/links\n- name: customers:start_again\n  description: Start a customer again\n  endpoints:\n  - POST /v4/customers/{id}/start_again\n- name: customers:delete\n  description: Delete a customer\n  endpoints:\n  - DELETE /v4/customers/{id}\n- name: customers:answer\n  description: Start an item's answer; Add a file to an item's answer; Send an item's answer\n  endpoints:\n\
  \  - POST /v4/requests_for_information/{id}/items/{position}/answer\n  - POST /v4/requests_for_information/{id}/items/{position}/files\n  - POST /v4/requests_for_information/{id}/items/{position}/submit\n- name: customers:verify\n  description: Send the customer's details; Send the customer's answers; Upload the customer's document; Submit the customer's verification; Send one of a business's people's details; Send one of a business's\n    people's answers; Upload one of a business's people's document; Submit one of a business's people's verification; Upload a person's selfie; Add one of a business's people; Change one of a business's\n    people; Remove one of a business's people\n  endpoints:\n  - POST /v4/customers/{id}/verification/details\n  - POST /v4/customers/{id}/verification/answers\n  - POST /v4/customers/{id}/verification/documents\n  - POST /v4/customers/{id}/verification/submit\n  - POST /v4/customers/{id}/people/{person_id}/verification/details\n  - POST /v4/customers/{id}/people/{person_id}/verification/answers\n\
  \  - POST /v4/customers/{id}/people/{person_id}/verification/documents\n  - POST /v4/customers/{id}/people/{person_id}/verification/submit\n  - POST /v4/customers/{id}/verification/selfie\n  - POST /v4/customers/{id}/verification/people\n  - PATCH /v4/customers/{id}/verification/people/{person_id}\n  - DELETE /v4/customers/{id}/verification/people/{person_id}\n- name: accounts:read\n  description: List accounts; Get an account; List a customer's accounts\n  endpoints:\n  - GET /v4/accounts\n  - GET /v4/accounts/{id}\n  - GET /v4/customers/{id}/accounts\n- name: accounts:write\n  description: Open a customer's account\n  endpoints:\n  - POST /v4/customers/{id}/accounts\n- name: money:read\n  description: List transfers; Get a transfer; List a customer's beneficiaries; Get a beneficiary; Get a beneficiary by its ID; Get your USDC balance; Get a customer's USDC balance; List funding wallets;\n    List a customer's collection accounts; Get a customer's collection account\n  endpoints:\n  -\
  \ GET /v4/transfers\n  - GET /v4/transfers/{id}\n  - GET /v4/customers/{id}/beneficiaries\n  - GET /v4/customers/{id}/beneficiaries/{beneficiary_id}\n  - GET /v4/beneficiaries/{id}\n  - GET /v4/balance\n  - GET /v4/customers/{id}/balance\n  - GET /v4/funding_wallets\n  - GET /v4/customers/{id}/virtual_accounts\n  - GET /v4/customers/{id}/virtual_accounts/{virtual_account_id}\n- name: beneficiaries:write\n  description: Add a beneficiary; Set a beneficiary's holder type or bank name; Remove a beneficiary\n  endpoints:\n  - POST /v4/customers/{id}/beneficiaries\n  - PATCH /v4/customers/{id}/beneficiaries/{beneficiary_id}\n  - DELETE /v4/customers/{id}/beneficiaries/{beneficiary_id}\n- name: money:write\n  description: Send or move money; Cancel a transfer; Retry creating your wallet; Turn on a customer's deposit wallet; Tag a deposit; Open a customer's collection account; Change a collection account's\n    network\n  endpoints:\n  - POST /v4/transfers\n  - POST /v4/transfers/{id}/cancel\n\
  \  - POST /v4/wallet\n  - POST /v4/customers/{id}/wallet\n  - POST /v4/transfers/{id}/tag\n  - POST /v4/customers/{id}/virtual_accounts\n  - PATCH /v4/customers/{id}/virtual_accounts/{virtual_account_id}\n- name: funding_wallets:write\n  description: Add a funding wallet; Remove a funding wallet\n  endpoints:\n  - POST /v4/funding_wallets\n  - DELETE /v4/funding_wallets/{id}\n- name: money:withdraw\n  description: Cancel a transfer; Withdraw USDC to a funding wallet\n  endpoints:\n  - POST /v4/transfers/{id}/cancel\n  - POST /v4/withdrawals\n- name: money:simulate\n  description: Get Fin's test funds; Simulate a USDC deposit; Simulate a deposit; Complete a transfer; Fail a transfer; Return a transfer\n  endpoints:\n  - GET /v4/sandbox/test_funds\n  - POST /v4/sandbox/deposits\n  - POST /v4/sandbox/customers/{id}/deposits\n  - POST /v4/sandbox/transfers/{id}/complete\n  - POST /v4/sandbox/transfers/{id}/fail\n  - POST /v4/sandbox/transfers/{id}/return\n  note: Sandbox keys only\n"
source_yaml_url: https://artifacts.apis.io/fin/scopes/fin-scopes.yml
summary_line: 20 scopes
tags:
- Company
- Payments
- Cross-Border Payments
- Stablecoins
- Fintech
- Money Movement
- Foreign Exchange
- Virtual Accounts
- Cryptocurrency
token_bound: false
token_urls: []
---
