---
api_specs:
- filename: corehost-io-account-api-openapi.yml
  format: yaml
  label: CoreHost Account API
  slug: corehost-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-account-api-openapi.yml
- filename: corehost-io-apps-api-openapi.yml
  format: yaml
  label: CoreHost Apps API
  slug: corehost-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-apps-api-openapi.yml
- filename: corehost-io-backups-api-openapi.yml
  format: yaml
  label: CoreHost Backups API
  slug: corehost-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-backups-api-openapi.yml
- filename: corehost-io-billing-api-openapi.yml
  format: yaml
  label: CoreHost Billing API
  slug: corehost-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-billing-api-openapi.yml
- filename: corehost-io-public-api-openapi.yml
  format: yaml
  label: CoreHost Public API
  slug: corehost-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-public-api-openapi.yml
- filename: corehost-io-requests-api-openapi.yml
  format: yaml
  label: CoreHost Requests API
  slug: corehost-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-requests-api-openapi.yml
- filename: corehost-io-settings-api-openapi.yml
  format: yaml
  label: CoreHost Settings API
  slug: corehost-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-settings-api-openapi.yml
- filename: corehost-io-token-management-api-openapi.yml
  format: yaml
  label: CoreHost Token management API
  slug: corehost-io-token-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-token-management-api-openapi.yml
authorization_urls: []
description: ''
docs: https://corehost.io/developers/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CoreHost Scopes
name_suffix: OAuth Scopes
note: The REST API uses scoped API tokens (bearer); the MCP server uses the same scopes over OAuth 2.1, advertised in its protected resource metadata.
oauth_evidence: true
overview: 'CoreHost publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CoreHost API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CoreHost
provider_slug: corehost-io
schemes: []
scope_count: 4
scope_names:
- read
- apps:write
- apps:delete
- billing:read
scopes:
- description: List and view apps, read app logs, list backups, read app settings, read your token info
  flows: []
  scope: read
- description: Start, stop, restart and kill apps; rebuild an app; create, restore and download backups; change app settings
  flows: []
  scope: apps:write
- description: Delete backups; delete apps
  flows: []
  scope: apps:delete
- description: Read your balance, billing ledger and invoices
  flows: []
  scope: billing:read
slug: corehost-io-scopes
source_filename: corehost-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: CoreHost token and OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://corehost.io/developers/api\ndocs: https://corehost.io/developers/api\nscopes:\n- name: read\n  description: List and view apps, read app logs, list backups, read app settings, read your token info\n- name: apps:write\n  description: Start, stop, restart and kill apps; rebuild an app; create, restore and download backups; change app settings\n- name: apps:delete\n  description: Delete backups; delete apps\n- name: billing:read\n  description: Read your balance, billing ledger and invoices\noauth:\n  resource: https://mcp.corehost.io/mcp\n  scopes_supported_source: https://mcp.corehost.io/.well-known/oauth-protected-resource\nnote: The REST API uses scoped API tokens (bearer); the MCP server uses the same scopes over OAuth 2.1, advertised in its protected resource metadata.\n"
source_yaml_url: https://artifacts.apis.io/corehost-io/scopes/corehost-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Hosting
- Managed Hosting
- Open Source
- Self-Hosting
- Cloud
- MCP
- Backups
token_bound: false
token_urls: []
---
