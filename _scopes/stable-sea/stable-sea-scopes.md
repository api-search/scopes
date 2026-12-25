---
api_specs:
- filename: stable-sea-accounts-api-openapi.yml
  format: yaml
  label: Stable Sea Accounts API
  slug: stable-sea-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-accounts-api-openapi.yml
- filename: stable-sea-automations-api-openapi.yml
  format: yaml
  label: Stable Sea Automations API
  slug: stable-sea-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-automations-api-openapi.yml
- filename: stable-sea-balances-and-portfolio-api-openapi.yml
  format: yaml
  label: Stable Sea Balances and portfolio API
  slug: stable-sea-balances-and-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-balances-and-portfolio-api-openapi.yml
- filename: stable-sea-bank-accounts-api-openapi.yml
  format: yaml
  label: Stable Sea Bank accounts API
  slug: stable-sea-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-bank-accounts-api-openapi.yml
- filename: stable-sea-controls-api-openapi.yml
  format: yaml
  label: Stable Sea Controls API
  slug: stable-sea-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-controls-api-openapi.yml
- filename: stable-sea-deposits-and-funding-api-openapi.yml
  format: yaml
  label: Stable Sea Deposits and funding API
  slug: stable-sea-deposits-and-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-deposits-and-funding-api-openapi.yml
- filename: stable-sea-destination-changes-api-openapi.yml
  format: yaml
  label: Stable Sea Destination changes API
  slug: stable-sea-destination-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-destination-changes-api-openapi.yml
- filename: stable-sea-events-and-webhooks-api-openapi.yml
  format: yaml
  label: Stable Sea Events and webhooks API
  slug: stable-sea-events-and-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-events-and-webhooks-api-openapi.yml
- filename: stable-sea-external-wallets-api-openapi.yml
  format: yaml
  label: Stable Sea External wallets API
  slug: stable-sea-external-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-external-wallets-api-openapi.yml
- filename: stable-sea-notifications-api-openapi.yml
  format: yaml
  label: Stable Sea Notifications API
  slug: stable-sea-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-notifications-api-openapi.yml
- filename: stable-sea-statements-api-openapi.yml
  format: yaml
  label: Stable Sea Statements API
  slug: stable-sea-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-statements-api-openapi.yml
- filename: stable-sea-swaps-api-openapi.yml
  format: yaml
  label: Stable Sea Swaps API
  slug: stable-sea-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-swaps-api-openapi.yml
- filename: stable-sea-trading-api-openapi.yml
  format: yaml
  label: Stable Sea Trading API
  slug: stable-sea-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-trading-api-openapi.yml
- filename: stable-sea-transactions-api-openapi.yml
  format: yaml
  label: Stable Sea Transactions API
  slug: stable-sea-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-transactions-api-openapi.yml
- filename: stable-sea-withdrawals-api-openapi.yml
  format: yaml
  label: Stable Sea Withdrawals API
  slug: stable-sea-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-withdrawals-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.stablesea.com/api/guides/mcp-reference
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Stable Sea Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Stable Sea publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Stable Sea API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Stable Sea
provider_slug: stable-sea
schemes: []
scope_count: 5
scope_names:
- customer.read
- customer.trade
- customer.trade_btc
- customer.withdraw
- customer.sensitive_read
scopes:
- description: Read business information (required baseline scope)
  flows: []
  scope: customer.read
- description: Buy and sell investments
  flows: []
  scope: customer.trade
- description: Buy and sell BTC; requires customer.trade
  flows: []
  scope: customer.trade_btc
- description: Withdraw to saved destinations
  flows: []
  scope: customer.withdraw
- description: Read full bank details
  flows: []
  scope: customer.sensitive_read
slug: stable-sea-scopes
source_filename: stable-sea-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.stablesea.com/api/guides/mcp-reference\ndocs: https://docs.stablesea.com/api/guides/mcp-reference\napplies_to: Stable Sea MCP OAuth connections (the REST API uses bearer API keys with permissions, listed under api_key_permissions)\nscopes:\n- name: customer.read\n  description: Read business information (required baseline scope)\n- name: customer.trade\n  description: Buy and sell investments\n- name: customer.trade_btc\n  description: Buy and sell BTC; requires customer.trade\n- name: customer.withdraw\n  description: Withdraw to saved destinations\n- name: customer.sensitive_read\n  description: Read full bank details\napi_key_permissions:\n- accounts:read\n- investments:automations_write\n- investments:btc_write\n- investments:read\n- investments:write\n- money:bank_accounts_sensitive_read\n- money:bank_accounts_write\n- money:deposits_write\n- money:external_wallets_write\n- money:read\n- money:statements_write\n\
  - money:swaps_write\n- money:withdrawals_write\n- notifications:read\n- webhooks:read\n- webhooks:write\napi_key_permissions_source: openapi/stable-sea-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stable-sea/scopes/stable-sea-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Stablecoins
- Payments
- Treasury Management
- Cash Management
- Digital Assets
- Tokenized Funds
- Fintech
token_bound: false
token_urls: []
---
