---
api_specs:
- filename: fintable-io-accounts-api-openapi.yml
  format: yaml
  label: Fintable Accounts API
  slug: fintable-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-accounts-api-openapi.yml
- filename: fintable-io-categorizer-api-openapi.yml
  format: yaml
  label: Fintable Categorizer API
  slug: fintable-io-categorizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-categorizer-api-openapi.yml
- filename: fintable-io-connections-api-openapi.yml
  format: yaml
  label: Fintable Connections API
  slug: fintable-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-connections-api-openapi.yml
- filename: fintable-io-docs-api-openapi.yml
  format: yaml
  label: Fintable Docs API
  slug: fintable-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-docs-api-openapi.yml
- filename: fintable-io-feedback-api-openapi.yml
  format: yaml
  label: Fintable Feedback API
  slug: fintable-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-feedback-api-openapi.yml
- filename: fintable-io-guide-api-openapi.yml
  format: yaml
  label: Fintable Guide API
  slug: fintable-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-guide-api-openapi.yml
- filename: fintable-io-institutions-api-openapi.yml
  format: yaml
  label: Fintable Institutions API
  slug: fintable-io-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-institutions-api-openapi.yml
- filename: fintable-io-integrations-api-openapi.yml
  format: yaml
  label: Fintable Integrations API
  slug: fintable-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-integrations-api-openapi.yml
- filename: fintable-io-me-api-openapi.yml
  format: yaml
  label: Fintable Me API
  slug: fintable-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-me-api-openapi.yml
- filename: fintable-io-openapi-json-api-openapi.yml
  format: yaml
  label: Fintable Openapi.json API
  slug: fintable-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-openapi-json-api-openapi.yml
- filename: fintable-io-prices-api-openapi.yml
  format: yaml
  label: Fintable Prices API
  slug: fintable-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-prices-api-openapi.yml
- filename: fintable-io-rates-api-openapi.yml
  format: yaml
  label: Fintable Rates API
  slug: fintable-io-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-rates-api-openapi.yml
- filename: fintable-io-sync-api-openapi.yml
  format: yaml
  label: Fintable Sync API
  slug: fintable-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-sync-api-openapi.yml
- filename: fintable-io-transactions-api-openapi.yml
  format: yaml
  label: Fintable Transactions API
  slug: fintable-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-transactions-api-openapi.yml
- filename: fintable-io-workspace-api-openapi.yml
  format: yaml
  label: Fintable Workspace API
  slug: fintable-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-workspace-api-openapi.yml
- filename: fintable-io-workspaces-api-openapi.yml
  format: yaml
  label: Fintable Workspaces API
  slug: fintable-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintable-io/openapi/fintable-io-workspaces-api-openapi.yml
authorization_urls:
- https://fintable.io/oauth/authorize
description: ''
docs: https://fintable.io/docs#scopes
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Fintable Scopes
name_suffix: OAuth Scopes
note: mcp:use is a superset accepted everywhere read or write is; plain read/write tokens are rejected by the MCP endpoint (docs, Scopes).
oauth_evidence: true
overview: 'Fintable publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fintable API on a user''s behalf.


  Tokens are issued from https://fintable.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fintable
provider_slug: fintable-io
schemes:
- flows:
  - authorizationUrl: https://fintable.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://fintable.io/oauth/token
  name: oauth2
  source: openapi/fintable-io-openapi.yml
scope_count: 3
scope_names:
- mcp:use
- read
- write
scopes:
- description: Full read and write access via the MCP server
  flows:
  - authorizationCode
  scope: mcp:use
- description: Read all data on the account, mint connection links, and move a sync start date earlier
  flows:
  - authorizationCode
  scope: read
- description: Modify data on the account
  flows:
  - authorizationCode
  scope: write
slug: fintable-io-scopes
source_filename: fintable-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://fintable.io/docs#scopes\n- openapi/fintable-io-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/fintable-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://fintable.io/oauth/authorize\n    tokenUrl: https://fintable.io/oauth/token\nscopes:\n- scope: mcp:use\n  description: Full read and write access via the MCP server\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fintable-io-openapi.yml\n  docs_description: Full read and write access, for MCP clients (Claude, ChatGPT, Codex)\n- scope: read\n  description: Read all data on the account, mint connection links, and move a sync start date earlier\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fintable-io-openapi.yml\n  docs_description: Read all data on the account, mint connection links, and move a sync start date earlier\n- scope: write\n  description: Modify data on the account\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/fintable-io-openapi.yml\n  docs_description: Modify data — rename, categorize, enable/disable, delete, sync\ndocs: https://fintable.io/docs#scopes\nnote: mcp:use is a superset accepted everywhere read or write is; plain read/write tokens are rejected by the MCP endpoint (docs, Scopes).\n"
source_yaml_url: https://artifacts.apis.io/fintable-io/scopes/fintable-io-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Personal Finance
- Open Banking
- Bank Data Aggregation
- Spreadsheets
- Transaction
- MCP
- Fintech
token_bound: false
token_urls:
- https://fintable.io/oauth/token
---
