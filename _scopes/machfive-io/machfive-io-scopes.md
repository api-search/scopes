---
api_specs:
- filename: machfive-io-campaigns-openapi-generated.yml
  format: yaml
  label: MachFive Campaigns API
  slug: campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-campaigns-openapi-generated.yml
- filename: machfive-io-core-openapi-generated.yml
  format: yaml
  label: MachFive core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-core-openapi-generated.yml
- filename: machfive-io-generation-openapi-generated.yml
  format: yaml
  label: MachFive generation API
  slug: generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-generation-openapi-generated.yml
- filename: machfive-io-lists-openapi-generated.yml
  format: yaml
  label: MachFive lists API
  slug: lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-lists-openapi-generated.yml
- filename: machfive-io-workspace-openapi-generated.yml
  format: yaml
  label: MachFive Workspace API
  slug: workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-workspace-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://developer.machfive.co/guides/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MachFive Scopes
name_suffix: OAuth Scopes
note: These are API-key scopes, not OAuth 2.0 scopes. MachFive documents no OAuth flow; a key is created in the app and optionally restricted to these scopes. Keys created without explicit scopes have full access (backward compatibility). A missing scope returns 403 FORBIDDEN with detail listing required and present scopes.
oauth_evidence: true
overview: 'MachFive publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MachFive API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MachFive
provider_slug: machfive-io
schemes: []
scope_count: 10
scope_names:
- campaigns:read
- campaigns:write
- lists:read
- lists:write
- workspace:read
- workspace:write
- signatures:read
- signatures:write
- inbox:write
- credits:read
scopes:
- description: List campaigns, read selections, documents, target audiences, asset options, and build status.
  flows: []
  scope: campaigns:read
- description: Generate sequences and previews; create campaigns, submit target audiences and asset selections, and trigger value-prop generation / builds.
  flows: []
  scope: campaigns:write
- description: List lead lists, read list status, export results.
  flows: []
  scope: lists:read
- description: Rename and delete lists, reprocess lists.
  flows: []
  scope: lists:write
- description: Read the workspace profile, documents, and regeneration status.
  flows: []
  scope: workspace:read
- description: Update workspace details, import documents/URLs, regenerate documents.
  flows: []
  scope: workspace:write
- description: List email signatures.
  flows: []
  scope: signatures:read
- description: Create, update, and delete email signatures.
  flows: []
  scope: signatures:write
- description: Send a reply in a lead's campaign thread.
  flows: []
  scope: inbox:write
- description: Read credit balance and run credit checks.
  flows: []
  scope: credits:read
slug: machfive-io-scopes
source_filename: machfive-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer.machfive.co/guides/authentication\ndocs: https://developer.machfive.co/guides/authentication\nnote: These are API-key scopes, not OAuth 2.0 scopes. MachFive documents no OAuth flow; a key is created in the app and optionally restricted to these scopes. Keys created without explicit scopes have full access (backward compatibility). A missing scope returns 403 FORBIDDEN with detail listing required and present scopes.\nscheme: api-key\nscopes:\n- name: campaigns:read\n  description: List campaigns, read selections, documents, target audiences, asset options, and build status.\n- name: campaigns:write\n  description: Generate sequences and previews; create campaigns, submit target audiences and asset selections, and trigger value-prop generation / builds.\n- name: lists:read\n  description: List lead lists, read list status, export results.\n- name: lists:write\n  description: Rename and delete lists, reprocess\
  \ lists.\n- name: workspace:read\n  description: Read the workspace profile, documents, and regeneration status.\n- name: workspace:write\n  description: Update workspace details, import documents/URLs, regenerate documents.\n- name: signatures:read\n  description: List email signatures.\n- name: signatures:write\n  description: Create, update, and delete email signatures.\n- name: inbox:write\n  description: Send a reply in a lead's campaign thread.\n- name: credits:read\n  description: Read credit balance and run credit checks.\n"
source_yaml_url: https://artifacts.apis.io/machfive-io/scopes/machfive-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Cold Email
- Sales Outreach
- Lead Generation
- Email Marketing
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
