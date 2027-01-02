---
api_specs:
- filename: impulsewatch-io-openapi-generated.yml
  format: yaml
  label: ImpulseWatch REST API
  slug: impulsewatch-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsewatch-io/openapi/_ae-authored/impulsewatch-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://github.com/ImpulseHosting/impulsewatch-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ImpulseWatch Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the hosted MCP server only; the REST API uses bearer API keys with RBAC roles (viewer, editor, admin) rather than OAuth scopes.
oauth_evidence: true
overview: 'ImpulseWatch publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ImpulseWatch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ImpulseWatch
provider_slug: impulsewatch-io
schemes: []
scope_count: 2
scope_names:
- mcp:tools
- mcp:read
scopes:
- description: Full workspace access (Editor) through MCP tools
  flows: []
  scope: mcp:tools
- description: Read-only inspection (Viewer)
  flows: []
  scope: mcp:read
slug: impulsewatch-io-scopes
source_filename: impulsewatch-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.impulsewatch.io/.well-known/oauth-protected-resource\ndocs: https://github.com/ImpulseHosting/impulsewatch-mcp\nscopes:\n- name: mcp:tools\n  description: Full workspace access (Editor) through MCP tools\n  surface: hosted MCP\n- name: mcp:read\n  description: Read-only inspection (Viewer)\n  surface: hosted MCP\nnote: OAuth applies to the hosted MCP server only; the REST API uses bearer API keys with RBAC roles (viewer, editor,\n  admin) rather than OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/impulsewatch-io/scopes/impulsewatch-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Uptime Monitoring
- Observability
- Incident Management
- Status Pages
- Synthetic Monitoring
- Database Monitoring
- MCP
token_bound: false
token_urls: []
---
