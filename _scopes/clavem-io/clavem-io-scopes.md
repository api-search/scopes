---
api_specs:
- filename: clavem-io-openapi-generated.yml
  format: yaml
  label: Clavem API
  slug: clavem-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clavem-io/openapi/_ae-authored/clavem-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://clavem.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Clavem Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Clavem publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Clavem API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Clavem
provider_slug: clavem-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read-only access through the MCP server (published in scopes_supported).
  flows: []
  scope: mcp:read
- description: Change access through the MCP server (published in scopes_supported).
  flows: []
  scope: mcp:write
slug: clavem-io-scopes
source_filename: clavem-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Clavem OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://clavem.io/.well-known/oauth-protected-resource/mcp ; https://clavem.io/docs/mcp\ndocs: https://clavem.io/docs/mcp\napplies_to: MCP server (https://clavem.io/mcp) only; OAuth access tokens are refused by the management API with 401.\nscopes:\n- name: mcp:read\n  description: Read-only access through the MCP server (published in scopes_supported).\n- name: mcp:write\n  description: Change access through the MCP server (published in scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/clavem-io/scopes/clavem-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Software Licensing
- License Keys
- Payments
- Developer Tools
- MCP
- Software-as-a-Service
token_bound: false
token_urls: []
---
