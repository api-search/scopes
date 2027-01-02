---
api_specs:
- filename: grddd-io-executions-api-openapi.yml
  format: yaml
  label: GRDDD Executions API
  slug: grddd-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grddd-io/openapi/grddd-io-executions-api-openapi.yml
- filename: grddd-io-systems-api-openapi.yml
  format: yaml
  label: GRDDD Systems API
  slug: grddd-io-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grddd-io/openapi/grddd-io-systems-api-openapi.yml
- filename: grddd-io-workflows-api-openapi.yml
  format: yaml
  label: GRDDD Workflows API
  slug: grddd-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grddd-io/openapi/grddd-io-workflows-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.grddd.io/connect/claude
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GRDDD Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GRDDD publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GRDDD API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GRDDD
provider_slug: grddd-io
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Access to the GRDDD MCP server for the one Environment chosen at sign-in.
  flows: []
  scope: mcp
- description: Issue a refresh token (grant type refresh_token is supported).
  flows: []
  scope: offline_access
slug: grddd-io-scopes
source_filename: grddd-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: GRDDD OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.grddd.io/.well-known/oauth-authorization-server\n- https://www.grddd.io/.well-known/oauth-protected-resource\ndocs: https://www.grddd.io/connect/claude\nresource: https://www.grddd.io/api/mcp\nscopes:\n- name: mcp\n  description: Access to the GRDDD MCP server for the one Environment chosen at sign-in.\n- name: offline_access\n  description: Issue a refresh token (grant type refresh_token is supported).\n"
source_yaml_url: https://artifacts.apis.io/grddd-io/scopes/grddd-io-scopes.yml
summary_line: 2 scopes
tags:
- AI Agents
- Agent Governance
- Approvals
- Audit Trail
- MCP
- Workflows
- Automation
- Company
token_bound: false
token_urls: []
---
