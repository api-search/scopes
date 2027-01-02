---
api_specs:
- filename: flitch-io-audit-api-openapi.yml
  format: yaml
  label: Flitch Audit API
  slug: flitch-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-audit-api-openapi.yml
- filename: flitch-io-calculations-api-openapi.yml
  format: yaml
  label: Flitch Calculations API
  slug: flitch-io-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-calculations-api-openapi.yml
- filename: flitch-io-changes-api-openapi.yml
  format: yaml
  label: Flitch Changes API
  slug: flitch-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-changes-api-openapi.yml
- filename: flitch-io-connections-api-openapi.yml
  format: yaml
  label: Flitch Connections API
  slug: flitch-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-connections-api-openapi.yml
- filename: flitch-io-dashboards-api-openapi.yml
  format: yaml
  label: Flitch Dashboards API
  slug: flitch-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-dashboards-api-openapi.yml
- filename: flitch-io-datasets-api-openapi.yml
  format: yaml
  label: Flitch Datasets API
  slug: flitch-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-datasets-api-openapi.yml
- filename: flitch-io-me-api-openapi.yml
  format: yaml
  label: Flitch Me API
  slug: flitch-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-me-api-openapi.yml
- filename: flitch-io-space-api-openapi.yml
  format: yaml
  label: Flitch Space API
  slug: flitch-io-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-space-api-openapi.yml
- filename: flitch-io-tables-api-openapi.yml
  format: yaml
  label: Flitch Tables API
  slug: flitch-io-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-tables-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.flitch.io/api/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Flitch Scopes
name_suffix: OAuth Scopes
note: The REST API's scopes are attached to API keys (the spec declares only http bearer, not oauth2); session tokens carry no scopes. The MCP server's OAuth scopes are read from its protected-resource metadata (https://app.flitch.io/.well-known/oauth-protected-resource, HTTP 200, 2026-12-25).
oauth_evidence: true
overview: 'Flitch publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Flitch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Flitch
provider_slug: flitch-io
schemes: []
scope_count: 6
scope_names:
- data:read
- tables:write
- artifacts:read
- audit:read
- data:write
- artifacts:write
scopes:
- description: reads datasets, connection queries, and table rows.
  flows: []
  scope: data:read
- description: inserts, updates, and deletes input-table rows.
  flows: []
  scope: tables:write
- description: reads the names, published links, and view counts of dashboards, apps and reports. Keys granted it under its earlier name, dashboards:read, keep working.
  flows: []
  scope: artifacts:read
- description: polls the audit feed. Business plan only. Covers every team in the business; only a business admin or owner is offered it.
  flows: []
  scope: audit:read
- description: Listed in the MCP server's scopes_supported; the docs do not describe it further.
  flows: []
  scope: data:write
- description: Listed in the MCP server's scopes_supported; the docs do not describe it further.
  flows: []
  scope: artifacts:write
slug: flitch-io-scopes
source_filename: flitch-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Flitch scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.flitch.io/llms-full.txt\nsource_page: https://docs.flitch.io/api/authentication\nsource_note: The page is listed in docs.flitch.io/llms.txt but its HTML and .md URLs answered HTTP 404 on 2026-12-25; its full text (with its Source line) was read from llms-full.txt (HTTP 200).\ndocs: https://docs.flitch.io/api/authentication\nnote: >-\n  The REST API's scopes are attached to API keys (the spec declares only http bearer, not oauth2);\n  session tokens carry no scopes. The MCP server's OAuth scopes are read from its protected-resource\n  metadata (https://app.flitch.io/.well-known/oauth-protected-resource, HTTP 200, 2026-12-25).\nscopes:\n- name: data:read\n  applies_to: rest-api-key\n  description: reads datasets, connection queries, and table rows.\n- name: tables:write\n  applies_to: rest-api-key\n  description: inserts, updates, and deletes input-table rows.\n- name: artifacts:read\n  applies_to:\
  \ [rest-api-key, mcp-oauth]\n  description: reads the names, published links, and view counts of dashboards, apps and reports. Keys granted it under its earlier name, dashboards:read, keep working.\n  aliases: [dashboards:read]\n- name: audit:read\n  applies_to: rest-api-key\n  description: polls the audit feed. Business plan only. Covers every team in the business; only a business admin or owner is offered it.\n  plan: Business\n- name: data:write\n  applies_to: mcp-oauth\n  description: Listed in the MCP server's scopes_supported; the docs do not describe it further.\n  source: https://app.flitch.io/.well-known/oauth-protected-resource\n- name: artifacts:write\n  applies_to: mcp-oauth\n  description: Listed in the MCP server's scopes_supported; the docs do not describe it further.\n  source: https://app.flitch.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/flitch-io/scopes/flitch-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Business Intelligence
- Dashboards
- Analytics
- Artificial Intelligence
- App Builder
- Workflows
- MCP
- Data Integration
token_bound: false
token_urls: []
---
