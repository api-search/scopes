---
api_specs:
- filename: upflow-actions-api-openapi.yml
  format: yaml
  label: Upflow Actions API
  slug: upflow-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-actions-api-openapi.yml
- filename: upflow-assigned-users-api-openapi.yml
  format: yaml
  label: Upflow Assigned Users API
  slug: upflow-assigned-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-assigned-users-api-openapi.yml
- filename: upflow-bank-accounts-api-openapi.yml
  format: yaml
  label: Upflow Bank Accounts API
  slug: upflow-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-bank-accounts-api-openapi.yml
- filename: upflow-contacts-api-openapi.yml
  format: yaml
  label: Upflow Contacts API
  slug: upflow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-contacts-api-openapi.yml
- filename: upflow-credit-notes-api-openapi.yml
  format: yaml
  label: Upflow Credit Notes API
  slug: upflow-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-credit-notes-api-openapi.yml
- filename: upflow-custom-fields-api-openapi.yml
  format: yaml
  label: Upflow Custom Fields API
  slug: upflow-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-custom-fields-api-openapi.yml
- filename: upflow-customers-api-openapi.yml
  format: yaml
  label: Upflow Customers API
  slug: upflow-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-customers-api-openapi.yml
- filename: upflow-dunning-plans-api-openapi.yml
  format: yaml
  label: Upflow Dunning Plans API
  slug: upflow-dunning-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-dunning-plans-api-openapi.yml
- filename: upflow-invoices-api-openapi.yml
  format: yaml
  label: Upflow Invoices API
  slug: upflow-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-invoices-api-openapi.yml
- filename: upflow-notes-api-openapi.yml
  format: yaml
  label: Upflow Notes API
  slug: upflow-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-notes-api-openapi.yml
- filename: upflow-operations-api-openapi.yml
  format: yaml
  label: Upflow Operations API
  slug: upflow-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-operations-api-openapi.yml
- filename: upflow-payments-api-openapi.yml
  format: yaml
  label: Upflow Payments API
  slug: upflow-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-payments-api-openapi.yml
- filename: upflow-refunds-api-openapi.yml
  format: yaml
  label: Upflow Refunds API
  slug: upflow-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-refunds-api-openapi.yml
- filename: upflow-users-api-openapi.yml
  format: yaml
  label: Upflow Users API
  slug: upflow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.upflow.io/en-us/technical-documentation/mcp-server/overview
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Upflow Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Upflow publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Upflow API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Upflow
provider_slug: upflow
schemes: []
scope_count: 3
scope_names:
- mcp:read
- openid
- offline_access
scopes:
- description: Read-only access to Upflow data through the MCP server, bounded by the user's existing Upflow permissions in each MCP-enabled organization. Advertised in the protected-resource metadata and the 401 WWW-Authenticate challenge.
  flows: []
  scope: mcp:read
- description: OpenID Connect sign-in scope advertised by the Upflow authorization server.
  flows: []
  scope: openid
- description: Refresh-token scope advertised by the Upflow authorization server (grant types authorization_code and refresh_token).
  flows: []
  scope: offline_access
slug: upflow-scopes
source_filename: upflow-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.upflow.io/.well-known/oauth-authorization-server\ndocs: https://docs.upflow.io/en-us/technical-documentation/mcp-server/overview\napplies_to: Upflow MCP Server (https://api.upflow.io/mcp). The REST API itself uses X-Api-Key / X-Api-Secret headers and declares no OAuth scopes.\nscopes:\n- name: mcp:read\n  description: Read-only access to Upflow data through the MCP server, bounded by the user's existing Upflow permissions in each MCP-enabled organization. Advertised in the protected-resource metadata and the 401 WWW-Authenticate challenge.\n  source: https://api.upflow.io/.well-known/oauth-protected-resource/mcp\n- name: openid\n  description: OpenID Connect sign-in scope advertised by the Upflow authorization server.\n  source: https://api.upflow.io/.well-known/oauth-authorization-server\n- name: offline_access\n  description: Refresh-token scope advertised by the Upflow authorization server (grant types authorization_code\
  \ and refresh_token).\n  source: https://api.upflow.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/upflow/scopes/upflow-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Accounts Receivable
- Collection
- Invoicing
- Payments
- Finance
- Cash Application
- MCP
token_bound: false
token_urls: []
---
