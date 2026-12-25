---
api_specs:
- filename: letterdrop-accounts-api-openapi.yml
  format: yaml
  label: Letterdrop Accounts API
  slug: letterdrop-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-accounts-api-openapi.yml
- filename: letterdrop-analytics-api-openapi.yml
  format: yaml
  label: Letterdrop Analytics API
  slug: letterdrop-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-analytics-api-openapi.yml
- filename: letterdrop-buyer-filters-api-openapi.yml
  format: yaml
  label: Letterdrop Buyer filters API
  slug: letterdrop-buyer-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-buyer-filters-api-openapi.yml
- filename: letterdrop-company-context-api-openapi.yml
  format: yaml
  label: Letterdrop Company context API
  slug: letterdrop-company-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-company-context-api-openapi.yml
- filename: letterdrop-contacts-api-openapi.yml
  format: yaml
  label: Letterdrop Contacts API
  slug: letterdrop-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-contacts-api-openapi.yml
- filename: letterdrop-filters-api-openapi.yml
  format: yaml
  label: Letterdrop Filters API
  slug: letterdrop-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-filters-api-openapi.yml
- filename: letterdrop-public-profiles-api-openapi.yml
  format: yaml
  label: Letterdrop Public profiles API
  slug: letterdrop-public-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-public-profiles-api-openapi.yml
- filename: letterdrop-target-accounts-api-openapi.yml
  format: yaml
  label: Letterdrop Target accounts API
  slug: letterdrop-target-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-target-accounts-api-openapi.yml
- filename: letterdrop-vendors-api-openapi.yml
  format: yaml
  label: Letterdrop Vendors API
  slug: letterdrop-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-vendors-api-openapi.yml
- filename: letterdrop-workflows-api-openapi.yml
  format: yaml
  label: Letterdrop Workflows API
  slug: letterdrop-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-workflows-api-openapi.yml
- filename: letterdrop-workspaces-api-openapi.yml
  format: yaml
  label: Letterdrop Workspaces API
  slug: letterdrop-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-workspaces-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.letterdrop.com/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Letterdrop Scopes
name_suffix: OAuth Scopes
note: Scopes apply to MCP OAuth bearer tokens only; a workspace API key has full access to its workspace. The OpenAPI does not declare an oauth2 scheme, so these come from the docs.
oauth_evidence: true
overview: 'Letterdrop publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Letterdrop API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Letterdrop
provider_slug: letterdrop
schemes: []
scope_count: 2
scope_names:
- mcp.read
- mcp.write
scopes:
- description: Every read in this API. Part of every token.
  flows: []
  scope: mcp.read
- description: 'The writes: account actions (claiming, dismissing and confirming accounts), adding and removing target accounts, editing the Knowledge Base (buyer filters and company context), and switching the active workspace.'
  flows: []
  scope: mcp.write
slug: letterdrop-scopes
source_filename: letterdrop-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.letterdrop.com/authentication.md\ndocs: https://docs.letterdrop.com/authentication\nnote: Scopes apply to MCP OAuth bearer tokens only; a workspace API key has full access to its workspace. The OpenAPI does not declare an oauth2 scheme, so these come from the docs.\nscopes:\n- name: mcp.read\n  description: Every read in this API. Part of every token.\n- name: mcp.write\n  description: \"The writes: account actions (claiming, dismissing and confirming accounts), adding and removing target accounts, editing the Knowledge Base (buyer filters and company context), and switching the active workspace.\"\n  operations: [updateAccountWorkState, addTargetAccounts, removeTargetAccounts, updateBuyerFilters, updateCompanyContext, setActiveWorkspace]\n  note: \"A Knowledge Base edit also needs a workspace member who can edit settings: a token issued to a Viewer gets a 403 even with mcp.write.\"\n"
source_yaml_url: https://artifacts.apis.io/letterdrop/scopes/letterdrop-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Sales Intelligence
- Competitive Intelligence
- Buyer Intent
- B2B Sales
- Account Based Marketing
- Webhooks
- REST API
token_bound: false
token_urls: []
---
