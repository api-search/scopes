---
api_specs:
- filename: litehost-io-authentication-api-openapi.yml
  format: yaml
  label: Litehost Authentication API
  slug: litehost-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-authentication-api-openapi.yml
- filename: litehost-io-domains-api-openapi.yml
  format: yaml
  label: Litehost Domains API
  slug: litehost-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-domains-api-openapi.yml
- filename: litehost-io-projects-api-openapi.yml
  format: yaml
  label: Litehost Projects API
  slug: litehost-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-projects-api-openapi.yml
- filename: litehost-io-system-api-openapi.yml
  format: yaml
  label: Litehost System API
  slug: litehost-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-system-api-openapi.yml
- filename: litehost-io-user-api-openapi.yml
  format: yaml
  label: Litehost User API
  slug: litehost-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-user-api-openapi.yml
- filename: litehost-io-workspaces-api-openapi.yml
  format: yaml
  label: Litehost Workspaces API
  slug: litehost-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-workspaces-api-openapi.yml
authorization_urls: []
description: ''
docs: https://connect.litehost.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Litehost Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Litehost publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Litehost API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Litehost
provider_slug: litehost-io
schemes: []
scope_count: 1
scope_names:
- projects
scopes:
- description: The only scope advertised in scopes_supported by the Connect authorization server and the MCP protected-resource metadata; used by the MCP OAuth 2.1 flow.
  flows: []
  scope: projects
slug: litehost-io-scopes
source_filename: litehost-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://connect.litehost.io/.well-known/oauth-protected-resource\n- https://connect.litehost.io/.well-known/oauth-authorization-server\ndocs: https://connect.litehost.io/llms.txt\nscopes:\n- name: projects\n  description: The only scope advertised in scopes_supported by the Connect authorization server and the MCP protected-resource metadata; used by the MCP OAuth 2.1 flow.\n"
source_yaml_url: https://artifacts.apis.io/litehost-io/scopes/litehost-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Hosting
- Static Sites
- File Sharing
- Link Sharing
- QR Codes
- MCP
- AI Agents
- Deployment
token_bound: false
token_urls: []
---
