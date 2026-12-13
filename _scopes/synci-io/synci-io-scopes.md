---
api_specs:
- filename: synci-io-accounts-api-openapi.yml
  format: yaml
  label: Synci Accounts API
  slug: synci-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-accounts-api-openapi.yml
- filename: synci-io-connections-api-openapi.yml
  format: yaml
  label: Synci Connections API
  slug: synci-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-connections-api-openapi.yml
- filename: synci-io-google-sheets-api-openapi.yml
  format: yaml
  label: Synci Google Sheets API
  slug: synci-io-google-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-google-sheets-api-openapi.yml
- filename: synci-io-imports-api-openapi.yml
  format: yaml
  label: Synci Imports API
  slug: synci-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-imports-api-openapi.yml
- filename: synci-io-institutions-api-openapi.yml
  format: yaml
  label: Synci Institutions API
  slug: synci-io-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-institutions-api-openapi.yml
- filename: synci-io-investments-api-openapi.yml
  format: yaml
  label: Synci Investments API
  slug: synci-io-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-investments-api-openapi.yml
- filename: synci-io-loans-api-openapi.yml
  format: yaml
  label: Synci Loans API
  slug: synci-io-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-loans-api-openapi.yml
- filename: synci-io-lunch-money-api-openapi.yml
  format: yaml
  label: Synci Lunch Money API
  slug: synci-io-lunch-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-lunch-money-api-openapi.yml
- filename: synci-io-manual-accounts-api-openapi.yml
  format: yaml
  label: Synci Manual accounts API
  slug: synci-io-manual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-manual-accounts-api-openapi.yml
- filename: synci-io-notion-api-openapi.yml
  format: yaml
  label: Synci Notion API
  slug: synci-io-notion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-notion-api-openapi.yml
- filename: synci-io-rule-logs-api-openapi.yml
  format: yaml
  label: Synci Rule Logs API
  slug: synci-io-rule-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-rule-logs-api-openapi.yml
- filename: synci-io-rules-api-openapi.yml
  format: yaml
  label: Synci Rules API
  slug: synci-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-rules-api-openapi.yml
- filename: synci-io-simplefin-api-openapi.yml
  format: yaml
  label: Synci Simple FIN API
  slug: synci-io-simplefin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-simplefin-api-openapi.yml
- filename: synci-io-transactions-api-openapi.yml
  format: yaml
  label: Synci Transactions API
  slug: synci-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transactions-api-openapi.yml
- filename: synci-io-transfer-links-api-openapi.yml
  format: yaml
  label: Synci Transfer Links API
  slug: synci-io-transfer-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transfer-links-api-openapi.yml
- filename: synci-io-transfer-logs-api-openapi.yml
  format: yaml
  label: Synci Transfer Logs API
  slug: synci-io-transfer-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transfer-logs-api-openapi.yml
- filename: synci-io-user-api-openapi.yml
  format: yaml
  label: Synci User API
  slug: synci-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-user-api-openapi.yml
- filename: synci-io-webhooks-api-openapi.yml
  format: yaml
  label: Synci Webhooks API
  slug: synci-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-webhooks-api-openapi.yml
- filename: synci-io-ynab-api-openapi.yml
  format: yaml
  label: Synci YNAB API
  slug: synci-io-ynab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-ynab-api-openapi.yml
authorization_urls:
- https://api.synci.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Synci Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Synci publishes 16 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Synci API on a user''s behalf.


  Tokens are issued from https://api.synci.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Synci
provider_slug: synci-io
schemes:
- flows:
  - authorizationUrl: https://api.synci.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.synci.io/oauth/token
  name: oauth2
  source: openapi/synci-io-openapi.yml
scope_count: 16
scope_names:
- accounts:read
- accounts:write
- destinations:read
- destinations:write
- financial-connections:read
- financial-connections:write
- profile:read
- rules:read
- rules:write
- sensitive:read
- transactions:read
- transactions:write
- transfer-links:read
- transfer-links:write
- webhooks:read
- webhooks:write
scopes:
- description: View your connected financial accounts and balances
  flows:
  - authorizationCode
  scope: accounts:read
- description: Update, sync, and remove your financial accounts, and change their settings
  flows:
  - authorizationCode
  scope: accounts:write
- description: View your connected destinations
  flows:
  - authorizationCode
  scope: destinations:read
- description: Connect, update, and remove destinations
  flows:
  - authorizationCode
  scope: destinations:write
- description: View your connected institutions
  flows:
  - authorizationCode
  scope: financial-connections:read
- description: Manage your connected institutions
  flows:
  - authorizationCode
  scope: financial-connections:write
- description: View your name, email, and profile details
  flows:
  - authorizationCode
  scope: profile:read
- description: View your rules and rule activity
  flows:
  - authorizationCode
  scope: rules:read
- description: Create, update, and delete rules, and undo rule actions
  flows:
  - authorizationCode
  scope: rules:write
- description: See sensitive identifiers like account numbers and account holder names
  flows:
  - authorizationCode
  scope: sensitive:read
- description: View your transactions
  flows:
  - authorizationCode
  scope: transactions:read
- description: Create, update, and delete your transactions
  flows:
  - authorizationCode
  scope: transactions:write
- description: View your transfer links and their transfer history
  flows:
  - authorizationCode
  scope: transfer-links:read
- description: Create, update, and delete transfer links, and undo transfers
  flows:
  - authorizationCode
  scope: transfer-links:write
- description: View your webhook endpoints
  flows:
  - authorizationCode
  scope: webhooks:read
- description: Create, update, and delete webhook endpoints, and rotate their secrets
  flows:
  - authorizationCode
  scope: webhooks:write
slug: synci-io-scopes
source_filename: synci-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/synci-io-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/synci-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.synci.io/oauth/authorize\n    tokenUrl: https://api.synci.io/oauth/token\nscopes:\n- scope: accounts:read\n  description: View your connected financial accounts and balances\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: accounts:write\n  description: Update, sync, and remove your financial accounts, and change their settings\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: destinations:read\n  description: View your connected destinations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: destinations:write\n  description: Connect, update, and remove destinations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n\
  - scope: financial-connections:read\n  description: View your connected institutions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: financial-connections:write\n  description: Manage your connected institutions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: profile:read\n  description: View your name, email, and profile details\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: rules:read\n  description: View your rules and rule activity\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: rules:write\n  description: Create, update, and delete rules, and undo rule actions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: sensitive:read\n  description: See sensitive identifiers like account numbers and account holder names\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n\
  - scope: transactions:read\n  description: View your transactions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: transactions:write\n  description: Create, update, and delete your transactions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: transfer-links:read\n  description: View your transfer links and their transfer history\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: transfer-links:write\n  description: Create, update, and delete transfer links, and undo transfers\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: webhooks:read\n  description: View your webhook endpoints\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n- scope: webhooks:write\n  description: Create, update, and delete webhook endpoints, and rotate their secrets\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/synci-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/synci-io/scopes/synci-io-scopes.yml
summary_line: 16 scopes · authorizationCode
tags:
- Company
- Fintech
- Banking
- Artificial Intelligence
- Integration
token_bound: false
token_urls:
- https://api.synci.io/oauth/token
---
