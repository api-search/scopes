---
api_specs:
- filename: accountingkit-dev-attachments-api-openapi.yml
  format: yaml
  label: AccountingKit Attachments API
  slug: accountingkit-dev-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-attachments-api-openapi.yml
- filename: accountingkit-dev-authentication-api-openapi.yml
  format: yaml
  label: AccountingKit Authentication API
  slug: accountingkit-dev-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-authentication-api-openapi.yml
- filename: accountingkit-dev-automations-api-openapi.yml
  format: yaml
  label: AccountingKit Automations API
  slug: accountingkit-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-automations-api-openapi.yml
- filename: accountingkit-dev-connections-api-openapi.yml
  format: yaml
  label: AccountingKit Connections API
  slug: accountingkit-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-connections-api-openapi.yml
- filename: accountingkit-dev-health-api-openapi.yml
  format: yaml
  label: AccountingKit Health API
  slug: accountingkit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-health-api-openapi.yml
- filename: accountingkit-dev-mcp-api-openapi.yml
  format: yaml
  label: AccountingKit MCP API
  slug: accountingkit-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-mcp-api-openapi.yml
- filename: accountingkit-dev-operations-api-openapi.yml
  format: yaml
  label: AccountingKit Operations API
  slug: accountingkit-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-operations-api-openapi.yml
- filename: accountingkit-dev-provider-actions-api-openapi.yml
  format: yaml
  label: AccountingKit Provider Actions API
  slug: accountingkit-dev-provider-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-provider-actions-api-openapi.yml
- filename: accountingkit-dev-reports-api-openapi.yml
  format: yaml
  label: AccountingKit Reports API
  slug: accountingkit-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-reports-api-openapi.yml
- filename: accountingkit-dev-resources-api-openapi.yml
  format: yaml
  label: AccountingKit Resources API
  slug: accountingkit-dev-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-resources-api-openapi.yml
- filename: accountingkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: AccountingKit Webhooks API
  slug: accountingkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.accountingkit.dev/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AccountingKit Scopes
name_suffix: OAuth Scopes
note: The /v1 REST API uses bearer API keys (no OAuth scopes). OAuth is documented for the MCP agent endpoint https://api.accountingkit.dev/mcp/agent (CIMD or DCR). Connection-scoped MCP tokens carry a permission preset, from CreateMcpTokenRequest in the OpenAPI.
oauth_evidence: true
overview: 'AccountingKit publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AccountingKit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AccountingKit
provider_slug: accountingkit-dev
schemes: []
scope_count: 2
scope_names:
- read_only
- read_write
scopes:
- description: Default permission preset for connection-scoped MCP bearer tokens; exposes only tools supported by the connection capability manifest.
  flows: []
  scope: read_only
- description: Permission preset allowing writes through the connection-scoped MCP token.
  flows: []
  scope: read_write
slug: accountingkit-dev-scopes
source_filename: accountingkit-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.accountingkit.dev/docs/mcp\ndocs: https://docs.accountingkit.dev/docs/mcp\nnote: The /v1 REST API uses bearer API keys (no OAuth scopes). OAuth is documented for the MCP agent endpoint https://api.accountingkit.dev/mcp/agent\n  (CIMD or DCR). Connection-scoped MCP tokens carry a permission preset, from CreateMcpTokenRequest in the OpenAPI.\nscopes:\n- name: read_only\n  description: Default permission preset for connection-scoped MCP bearer tokens; exposes only tools supported by\n    the connection capability manifest.\n  surface: mcp-connection-token\n- name: read_write\n  description: Permission preset allowing writes through the connection-scoped MCP token.\n  surface: mcp-connection-token\nresource_restriction: 'allowed_resources: optional list (1-25) of resource families; expires_in_days 1-365.'\n"
source_yaml_url: https://artifacts.apis.io/accountingkit-dev/scopes/accountingkit-dev-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Accounting
- Unified API
- Invoicing
- MCP
- Financial Data
- Integration
- Software-as-a-Service
token_bound: false
token_urls: []
---
