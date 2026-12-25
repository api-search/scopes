---
api_specs:
- filename: gorunner-io-connections-api-openapi.yml
  format: yaml
  label: GoRunner Connections API
  slug: gorunner-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-connections-api-openapi.yml
- filename: gorunner-io-editor-internals-api-openapi.yml
  format: yaml
  label: GoRunner Editor Internals API
  slug: gorunner-io-editor-internals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-editor-internals-api-openapi.yml
- filename: gorunner-io-embed-accounts-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: accounts API'
  slug: gorunner-io-embed-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-accounts-api-openapi.yml
- filename: gorunner-io-embed-ai-apps-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: AI apps API'
  slug: gorunner-io-embed-ai-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-ai-apps-api-openapi.yml
- filename: gorunner-io-embed-people-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: people API'
  slug: gorunner-io-embed-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-people-api-openapi.yml
- filename: gorunner-io-embed-product-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: product API'
  slug: gorunner-io-embed-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-product-api-openapi.yml
- filename: gorunner-io-embed-sign-in-api-openapi.yml
  format: yaml
  label: 'GoRunner Embed: sign-in API'
  slug: gorunner-io-embed-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-embed-sign-in-api-openapi.yml
- filename: gorunner-io-folders-api-openapi.yml
  format: yaml
  label: GoRunner Folders API
  slug: gorunner-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-folders-api-openapi.yml
- filename: gorunner-io-lifecycle-api-openapi.yml
  format: yaml
  label: GoRunner Lifecycle API
  slug: gorunner-io-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-lifecycle-api-openapi.yml
- filename: gorunner-io-pieces-api-openapi.yml
  format: yaml
  label: GoRunner Pieces API
  slug: gorunner-io-pieces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-pieces-api-openapi.yml
- filename: gorunner-io-runs-api-openapi.yml
  format: yaml
  label: GoRunner Runs API
  slug: gorunner-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-runs-api-openapi.yml
- filename: gorunner-io-service-api-openapi.yml
  format: yaml
  label: GoRunner Service API
  slug: gorunner-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-service-api-openapi.yml
- filename: gorunner-io-templates-api-openapi.yml
  format: yaml
  label: GoRunner Templates API
  slug: gorunner-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-templates-api-openapi.yml
- filename: gorunner-io-workflows-api-openapi.yml
  format: yaml
  label: GoRunner Workflows API
  slug: gorunner-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gorunner-io/openapi/gorunner-io-workflows-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.gorunner.io/api/authentication#permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GoRunner Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares http bearer schemes, not oauth2; operations name their permission in x-permission. The same ten permissions are the OAuth scopes the MCP sign-in accepts. workspace:manage and org:manage can never be given to a token.
oauth_evidence: true
overview: 'GoRunner publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GoRunner API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GoRunner
provider_slug: gorunner-io
schemes: []
scope_count: 12
scope_names:
- workflow:read
- workflow:write
- workflow:delete
- workflow:publish
- workflow:run
- connection:read
- connection:write
- connection:delete
- run:read
- run:manage
- offline_access
- runs:read
scopes:
- description: Read workflows, versions, variables, folders and templates. Export a workflow. Check a definition.
  flows: []
  scope: workflow:read
- description: Create, change, import, duplicate and move workflows. Change folders, tags, variables and templates.
  flows: []
  scope: workflow:write
- description: Delete workflows.
  flows: []
  scope: workflow:delete
- description: Publish and unpublish.
  flows: []
  scope: workflow:publish
- description: Start runs, in test or production, and run them again. Read a workflow’s webhook token.
  flows: []
  scope: workflow:run
- description: 'Read connections: name, app and state. Never their secrets.'
  flows: []
  scope: connection:read
- description: Create, change, test and replace connections. Start a sign-in.
  flows: []
  scope: connection:write
- description: Delete connections.
  flows: []
  scope: connection:delete
- description: Read runs, each step’s data, run streams and run stats.
  flows: []
  scope: run:read
- description: Cancel and delete runs. Approve or reject a held run.
  flows: []
  scope: run:manage
- description: Requested by an AI app at OAuth sign-in to obtain a refresh token (grr_).
  flows: []
  scope: offline_access
- description: 'Partner key scope ("Read runs only"): opens GET /api/embed/v1/accounts/{accountId}/runs and GET /api/embed/v1/accounts/{accountId}/runs/{runId}; every other route answers 403 FORBIDDEN.'
  flows: []
  scope: runs:read
slug: gorunner-io-scopes
source_filename: gorunner-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.gorunner.io/api/authentication\ndocs: https://docs.gorunner.io/api/authentication#permissions\nnote: The OpenAPI declares http bearer schemes, not oauth2; operations name their permission in x-permission. The same ten permissions are the OAuth scopes the MCP sign-in accepts. workspace:manage and\n  org:manage can never be given to a token.\nscopes:\n- name: workflow:read\n  description: Read workflows, versions, variables, folders and templates. Export a workflow. Check a definition.\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: workflow:write\n  description: Create, change, import, duplicate and move workflows. Change folders, tags, variables and templates.\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: workflow:delete\n  description: Delete workflows.\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: workflow:publish\n  description: Publish and unpublish.\n\
  \  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: workflow:run\n  description: Start runs, in test or production, and run them again. Read a workflow’s webhook token.\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: connection:read\n  description: 'Read connections: name, app and state. Never their secrets.'\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: connection:write\n  description: Create, change, test and replace connections. Start a sign-in.\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: connection:delete\n  description: Delete connections.\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: run:read\n  description: Read runs, each step’s data, run streams and run stats.\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: run:manage\n  description: Cancel and delete runs. Approve or reject a held run.\n  applies_to:\n  - API token (grt_)\n  - MCP OAuth (gra_)\n- name: offline_access\n\
  \  description: Requested by an AI app at OAuth sign-in to obtain a refresh token (grr_).\n  applies_to:\n  - MCP OAuth\n- name: runs:read\n  description: 'Partner key scope (\"Read runs only\"): opens GET /api/embed/v1/accounts/{accountId}/runs and GET /api/embed/v1/accounts/{accountId}/runs/{runId}; every other route answers 403 FORBIDDEN.'\n  applies_to:\n  - Partner key (gre_)\n  source: openapi/gorunner-io-partner-api-openapi.yml (embedKey description)\nsee_also:\n- https://docs.gorunner.io/mcp/oauth\n- https://docs.gorunner.io/mcp/permissions\n"
source_yaml_url: https://artifacts.apis.io/gorunner-io/scopes/gorunner-io-scopes.yml
summary_line: 12 scopes
tags:
- Company
- Workflow Automation
- AI Agents
- MCP
- Integrations
- Low Code
- Self-Hosted
- Developer Tools
token_bound: false
token_urls: []
---
