---
api_specs:
- filename: nohead-io-assets-api-openapi.yml
  format: yaml
  label: Nohead Assets API
  slug: nohead-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-assets-api-openapi.yml
- filename: nohead-io-audit-api-openapi.yml
  format: yaml
  label: Nohead Audit API
  slug: nohead-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-audit-api-openapi.yml
- filename: nohead-io-collections-api-openapi.yml
  format: yaml
  label: Nohead Collections API
  slug: nohead-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-collections-api-openapi.yml
- filename: nohead-io-deliveries-api-openapi.yml
  format: yaml
  label: Nohead Deliveries API
  slug: nohead-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-deliveries-api-openapi.yml
- filename: nohead-io-drafts-api-openapi.yml
  format: yaml
  label: Nohead Drafts API
  slug: nohead-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-drafts-api-openapi.yml
- filename: nohead-io-fields-api-openapi.yml
  format: yaml
  label: Nohead Fields API
  slug: nohead-io-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-fields-api-openapi.yml
- filename: nohead-io-migrations-api-openapi.yml
  format: yaml
  label: Nohead Migrations API
  slug: nohead-io-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-migrations-api-openapi.yml
- filename: nohead-io-organizations-api-openapi.yml
  format: yaml
  label: Nohead Organizations API
  slug: nohead-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-organizations-api-openapi.yml
- filename: nohead-io-projects-api-openapi.yml
  format: yaml
  label: Nohead Projects API
  slug: nohead-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-projects-api-openapi.yml
- filename: nohead-io-publishing-api-openapi.yml
  format: yaml
  label: Nohead Publishing API
  slug: nohead-io-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-publishing-api-openapi.yml
- filename: nohead-io-records-api-openapi.yml
  format: yaml
  label: Nohead Records API
  slug: nohead-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-records-api-openapi.yml
- filename: nohead-io-revisions-api-openapi.yml
  format: yaml
  label: Nohead Revisions API
  slug: nohead-io-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-revisions-api-openapi.yml
- filename: nohead-io-schema-changes-api-openapi.yml
  format: yaml
  label: Nohead Schema Changes API
  slug: nohead-io-schema-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-schema-changes-api-openapi.yml
- filename: nohead-io-search-api-openapi.yml
  format: yaml
  label: Nohead Search API
  slug: nohead-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-search-api-openapi.yml
- filename: nohead-io-system-api-openapi.yml
  format: yaml
  label: Nohead System API
  slug: nohead-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-system-api-openapi.yml
- filename: nohead-io-webhooks-api-openapi.yml
  format: yaml
  label: Nohead Webhooks API
  slug: nohead-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nohead-io/openapi/nohead-io-webhooks-api-openapi.yml
authorization_urls:
- https://api.nohead.io/oauth/authorize
description: ''
docs: https://docs.nohead.io/guides/api-keys
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Nohead Scopes
name_suffix: OAuth Scopes
note: The OAuth flow declares seven scopes; API keys additionally take webhooks:read, webhooks:write and audit:read (connections never manage webhooks, members, keys or billing). Published-only keys may hold only records:read, assets:read, search:read and schema:read. A request missing a scope is refused with 403 naming the scope.
oauth_evidence: true
overview: 'Nohead publishes 10 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nohead API on a user''s behalf.


  Tokens are issued from https://api.nohead.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nohead
provider_slug: nohead-io
schemes:
- description: 'An app a person connected (a chat app, an agent, the CLI): an OAuth

    access token for the API, acting as the person in the projects they

    chose, within their current role and the scopes they approved.

    Tokens for the MCP server work only there. A request may name one of

    its projects in a `Nohead-Project` header (`prj_…`), which keeps it

    to that project and resolves collections by slug there, as an API

    key''s requests do.'
  flows:
  - authorizationUrl: https://api.nohead.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.nohead.io/oauth/token
  name: connection
  source: openapi/nohead-io-openapi.yml
scope_count: 10
scope_names:
- assets:read
- assets:write
- records:read
- records:write
- schema:read
- schema:write
- search:read
- audit:read
- webhooks:read
- webhooks:write
scopes:
- description: Read assets
  flows:
  - authorizationCode
  scope: assets:read
- description: Upload, change and delete assets
  flows:
  - authorizationCode
  scope: assets:write
- description: Read records and their history
  flows:
  - authorizationCode
  scope: records:read
- description: Create, change, publish and delete records
  flows:
  - authorizationCode
  scope: records:write
- description: Read collections and fields
  flows:
  - authorizationCode
  scope: schema:read
- description: Change collections and fields
  flows:
  - authorizationCode
  scope: schema:write
- description: Search
  flows:
  - authorizationCode
  scope: search:read
- description: Read the activity log (API keys only; GET /v1/projects/{project_id}/audit-events)
  flows: []
  scope: audit:read
- description: Read webhooks and their payloads (API keys)
  flows: []
  scope: webhooks:read
- description: Manage webhooks (receives content) (API keys)
  flows: []
  scope: webhooks:write
slug: nohead-io-scopes
source_filename: nohead-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.nohead.io/guides/api-keys\nschemes:\n- name: connection\n  source: openapi/nohead-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.nohead.io/oauth/authorize\n    tokenUrl: https://api.nohead.io/oauth/token\n  description: 'An app a person connected (a chat app, an agent, the CLI): an OAuth\n\n    access token for the API, acting as the person in the projects they\n\n    chose, within their current role and the scopes they approved.\n\n    Tokens for the MCP server work only there. A request may name one of\n\n    its projects in a `Nohead-Project` header (`prj_…`), which keeps it\n\n    to that project and resolves collections by slug there, as an API\n\n    key''s requests do.'\nscopes:\n- scope: assets:read\n  description: Read assets\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nohead-io-openapi.yml\n- scope: assets:write\n  description: Upload, change and\
  \ delete assets\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nohead-io-openapi.yml\n- scope: records:read\n  description: Read records and their history\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nohead-io-openapi.yml\n- scope: records:write\n  description: Create, change, publish and delete records\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nohead-io-openapi.yml\n- scope: schema:read\n  description: Read collections and fields\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nohead-io-openapi.yml\n- scope: schema:write\n  description: Change collections and fields\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nohead-io-openapi.yml\n- scope: search:read\n  description: Search\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nohead-io-openapi.yml\n- scope: audit:read\n  description: Read the activity log (API keys only; GET /v1/projects/{project_id}/audit-events)\n  sources:\n  - https://docs.nohead.io/guides/api-keys\n\
  \  - https://docs.nohead.io/guides/history\n- scope: webhooks:read\n  description: Read webhooks and their payloads (API keys)\n  sources: &id001\n  - https://docs.nohead.io/guides/api-keys\n- scope: webhooks:write\n  description: Manage webhooks (receives content) (API keys)\n  sources: *id001\ndocs: https://docs.nohead.io/guides/api-keys\nnote: The OAuth flow declares seven scopes; API keys additionally take webhooks:read, webhooks:write and audit:read (connections never manage webhooks, members, keys or billing). Published-only keys may\n  hold only records:read, assets:read, search:read and schema:read. A request missing a scope is refused with 403 naming the scope.\n"
source_yaml_url: https://artifacts.apis.io/nohead-io/scopes/nohead-io-scopes.yml
summary_line: 10 scopes · authorizationCode
tags:
- Company
- Headless CMS
- Content Management
- Structured Data
- MCP
- AI Agents
- Search
- Webhook
token_bound: false
token_urls:
- https://api.nohead.io/oauth/token
---
