---
api_specs:
- filename: dune-xyz-content-api-openapi.yml
  format: yaml
  label: Dune Content API
  slug: dune-xyz-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-content-api-openapi.yml
- filename: dune-xyz-contracts-api-openapi.yml
  format: yaml
  label: Dune Contracts API
  slug: dune-xyz-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-contracts-api-openapi.yml
- filename: dune-xyz-dashboards-api-openapi.yml
  format: yaml
  label: Dune Dashboards API
  slug: dune-xyz-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-dashboards-api-openapi.yml
- filename: dune-xyz-datasets-api-openapi.yml
  format: yaml
  label: Dune Datasets API
  slug: dune-xyz-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-datasets-api-openapi.yml
- filename: dune-xyz-endpoints-api-openapi.yml
  format: yaml
  label: Dune Endpoints API
  slug: dune-xyz-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-endpoints-api-openapi.yml
- filename: dune-xyz-execution-api-openapi.yml
  format: yaml
  label: Dune Execution API
  slug: dune-xyz-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-execution-api-openapi.yml
- filename: dune-xyz-folders-api-openapi.yml
  format: yaml
  label: Dune Folders API
  slug: dune-xyz-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-folders-api-openapi.yml
- filename: dune-xyz-materialized-views-api-openapi.yml
  format: yaml
  label: Dune Materialized Views API
  slug: dune-xyz-materialized-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-materialized-views-api-openapi.yml
- filename: dune-xyz-pipelines-api-openapi.yml
  format: yaml
  label: Dune Pipelines API
  slug: dune-xyz-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-pipelines-api-openapi.yml
- filename: dune-xyz-queries-api-openapi.yml
  format: yaml
  label: Dune Queries API
  slug: dune-xyz-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-queries-api-openapi.yml
- filename: dune-xyz-query-api-openapi.yml
  format: yaml
  label: Dune Query API
  slug: dune-xyz-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-query-api-openapi.yml
- filename: dune-xyz-schedules-api-openapi.yml
  format: yaml
  label: Dune Schedules API
  slug: dune-xyz-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-schedules-api-openapi.yml
- filename: dune-xyz-sql-api-openapi.yml
  format: yaml
  label: Dune Sql API
  slug: dune-xyz-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-sql-api-openapi.yml
- filename: dune-xyz-uploads-api-openapi.yml
  format: yaml
  label: Dune Uploads API
  slug: dune-xyz-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-uploads-api-openapi.yml
- filename: dune-xyz-usage-api-openapi.yml
  format: yaml
  label: Dune Usage API
  slug: dune-xyz-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-usage-api-openapi.yml
- filename: dune-xyz-visualizations-api-openapi.yml
  format: yaml
  label: Dune Visualizations API
  slug: dune-xyz-visualizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-visualizations-api-openapi.yml
authorization_urls: []
description: ''
docs: https://dune.com/docs/api-reference/overview/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Dune Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares no oauth2 scheme; the REST API uses API-key scopes, and Dune MCP uses one OAuth scope (https://dune.com/docs/docs/agents/mcp.md).
oauth_evidence: true
overview: 'Dune publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dune API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dune
provider_slug: dune-xyz
schemes: []
scope_count: 3
scope_names:
- Read
- Read/Write
- mcp:dune:full
scopes:
- description: Read-only endpoints (query results, datasets, usage, status checks). Cannot use Dune MCP or the Dune CLI commands that call it.
  flows: []
  scope: Read
- description: Everything Read allows, plus mutating endpoints (create/update/archive queries, manage uploads, materialized views, pipelines). Required for Dune MCP and the full Dune CLI.
  flows: []
  scope: Read/Write
- description: OAuth 2.0 scope for the Dune MCP server at https://api.dune.com/mcp/v1.
  flows: []
  scope: mcp:dune:full
slug: dune-xyz-scopes
source_filename: dune-xyz-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://dune.com/docs/api-reference/overview/authentication.md\ndocs: https://dune.com/docs/api-reference/overview/authentication\nnote: The OpenAPI declares no oauth2 scheme; the REST API uses API-key scopes, and Dune MCP uses one OAuth scope (https://dune.com/docs/docs/agents/mcp.md).\nscopes:\n- name: Read\n  kind: api-key-scope\n  description: Read-only endpoints (query results, datasets, usage, status checks). Cannot use Dune MCP or the Dune CLI commands that call it.\n- name: Read/Write\n  kind: api-key-scope\n  description: Everything Read allows, plus mutating endpoints (create/update/archive queries, manage uploads, materialized views, pipelines). Required for Dune MCP and the full Dune CLI.\n- name: mcp:dune:full\n  kind: oauth2\n  description: OAuth 2.0 scope for the Dune MCP server at https://api.dune.com/mcp/v1.\n  source: https://dune.com/docs/docs/agents/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/dune-xyz/scopes/dune-xyz-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Blockchain
- Onchain Data
- Crypto
- Analytics
- SQL
- Data Warehouse
- Stablecoins
token_bound: false
token_urls: []
---
