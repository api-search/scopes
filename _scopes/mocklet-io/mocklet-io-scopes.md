---
api_specs:
- filename: mocklet-io-admin-api-openapi.yml
  format: yaml
  label: Mocklet Admin API
  slug: mocklet-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-admin-api-openapi.yml
- filename: mocklet-io-auth-api-openapi.yml
  format: yaml
  label: Mocklet Auth API
  slug: mocklet-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-auth-api-openapi.yml
- filename: mocklet-io-contracts-api-openapi.yml
  format: yaml
  label: Mocklet Contracts API
  slug: mocklet-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-contracts-api-openapi.yml
- filename: mocklet-io-management-api-openapi.yml
  format: yaml
  label: Mocklet Management API
  slug: mocklet-io-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-management-api-openapi.yml
- filename: mocklet-io-oauth-api-openapi.yml
  format: yaml
  label: Mocklet OAuth API
  slug: mocklet-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-oauth-api-openapi.yml
- filename: mocklet-io-runner-api-openapi.yml
  format: yaml
  label: Mocklet Runner API
  slug: mocklet-io-runner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-runner-api-openapi.yml
- filename: mocklet-io-setup-api-openapi.yml
  format: yaml
  label: Mocklet Setup API
  slug: mocklet-io-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-setup-api-openapi.yml
- filename: mocklet-io-sharing-api-openapi.yml
  format: yaml
  label: Mocklet Sharing API
  slug: mocklet-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-sharing-api-openapi.yml
- filename: mocklet-io-stats-api-openapi.yml
  format: yaml
  label: Mocklet Stats API
  slug: mocklet-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-stats-api-openapi.yml
- filename: mocklet-io-templates-api-openapi.yml
  format: yaml
  label: Mocklet Templates API
  slug: mocklet-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-templates-api-openapi.yml
- filename: mocklet-io-workspaces-api-openapi.yml
  format: yaml
  label: Mocklet Workspaces API
  slug: mocklet-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocklet-io/openapi/mocklet-io-workspaces-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.mocklet.io/reference/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Mocklet Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Mocklet publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mocklet API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mocklet
provider_slug: mocklet-io
schemes: []
scope_count: 3
scope_names:
- mocklet:read
- mocklet:write
- offline_access
scopes:
- description: Read-only tools.
  flows: []
  scope: mocklet:read
- description: All other tools.
  flows: []
  scope: mocklet:write
- description: Issues a refresh token (mor_ prefix).
  flows: []
  scope: offline_access
slug: mocklet-io-scopes
source_filename: mocklet-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Mocklet OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.mocklet.io/reference/api/auth.md\ndocs: https://docs.mocklet.io/reference/mcp\napplies_to: Remote MCP server (https://mcp.mocklet.io/mcp); the Management API itself uses JWT/service tokens\nauthorization_server: https://auth.mocklet.io\nprotected_resource_metadata: https://mcp.mocklet.io/.well-known/oauth-protected-resource/mcp\nscopes:\n- name: mocklet:read\n  description: Read-only tools.\n- name: mocklet:write\n  description: All other tools.\n- name: offline_access\n  description: Issues a refresh token (mor_ prefix).\ndefault: Without a scope parameter, the client gets mocklet:read mocklet:write. Unknown scopes are ignored.\n"
source_yaml_url: https://artifacts.apis.io/mocklet-io/scopes/mocklet-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- API Mocking
- Mock Servers
- HAR
- Testing
- API Contracts
- MCP
- Developer Tools
- Self-Hosted
token_bound: false
token_urls: []
---
