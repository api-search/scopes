---
api_specs:
- filename: angelwood-io-clients-api-openapi.yml
  format: yaml
  label: Angelwood Clients API
  slug: angelwood-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-clients-api-openapi.yml
- filename: angelwood-io-invoices-api-openapi.yml
  format: yaml
  label: Angelwood Invoices API
  slug: angelwood-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-invoices-api-openapi.yml
- filename: angelwood-io-me-api-openapi.yml
  format: yaml
  label: Angelwood Me API
  slug: angelwood-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-me-api-openapi.yml
- filename: angelwood-io-projects-api-openapi.yml
  format: yaml
  label: Angelwood Projects API
  slug: angelwood-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-projects-api-openapi.yml
- filename: angelwood-io-tasks-api-openapi.yml
  format: yaml
  label: Angelwood Tasks API
  slug: angelwood-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-tasks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://angelwood.io/docs/mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Angelwood Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Angelwood publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Angelwood API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Angelwood
provider_slug: angelwood-io
schemes: []
scope_count: 2
scope_names:
- profile
- email
scopes:
- description: Listed in scopes_supported of the MCP protected-resource metadata.
  flows: []
  scope: profile
- description: Listed in scopes_supported of the MCP protected-resource metadata.
  flows: []
  scope: email
slug: angelwood-io-scopes
source_filename: angelwood-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Angelwood OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.angelwood.io/.well-known/oauth-protected-resource/mcp\n- https://clerk.angelwood.io/.well-known/oauth-authorization-server\ndocs: https://angelwood.io/docs/mcp.md\napplies_to: MCP server (https://mcp.angelwood.io/mcp); the REST API uses API-key permissions (Read, Write, Admin), not OAuth scopes.\nscopes:\n- name: profile\n  description: Listed in scopes_supported of the MCP protected-resource metadata.\n- name: email\n  description: Listed in scopes_supported of the MCP protected-resource metadata.\nauthorization_server_scopes: [openid, profile, email, public_metadata, private_metadata, offline_access, 'user:org:read']\napi_key_permissions:\n- {name: Read, allows: Every GET endpoint}\n- {name: Write, allows: 'Read, plus creating clients and tasks'}\n- {name: Admin, allows: The same as write in this API}\n"
source_yaml_url: https://artifacts.apis.io/angelwood-io/scopes/angelwood-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Client Portals
- Professional Services
- Project Management
- Invoicing
- Time Tracking
- MCP
- Agencies
token_bound: false
token_urls: []
---
