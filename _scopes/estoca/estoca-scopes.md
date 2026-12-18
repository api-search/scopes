---
api_specs:
- filename: estoca-openapi-generated.yml
  format: yaml
  label: Estoca API
  slug: estoca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estoca/openapi/_ae-authored/estoca-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://developers.estoca.com.br/mcp-estoca/authentication.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Estoca Scopes
name_suffix: OAuth Scopes
note: Applies only to the MCP server. The REST API uses a fixed X-Api-Key and has no OAuth scopes. Protected-resource metadata fetched 2026-12-15 (HTTP 200).
oauth_evidence: true
overview: 'Estoca publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Estoca API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Estoca
provider_slug: estoca
schemes: []
scope_count: 1
scope_names:
- https://mcp.estoca.com.br/mcp/read
scopes:
- description: Read access to the Estoca MCP server tools; effective tools, stores and warehouses are decided per user by WMS permissions on each call.
  flows: []
  scope: https://mcp.estoca.com.br/mcp/read
slug: estoca-scopes
source_filename: estoca-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: https://mcp.estoca.com.br/.well-known/oauth-protected-resource/mcp\ndocs: https://developers.estoca.com.br/mcp-estoca/authentication.md\nnote: Applies only to the MCP server. The REST API uses a fixed X-Api-Key and has no OAuth scopes. Protected-resource metadata fetched 2026-12-15 (HTTP 200).\nscopes:\n- name: https://mcp.estoca.com.br/mcp/read\n  description: Read access to the Estoca MCP server tools; effective tools, stores and warehouses are decided per user by WMS permissions on each call.\n"
source_yaml_url: https://artifacts.apis.io/estoca/scopes/estoca-scopes.yml
summary_line: 1 scope
tags:
- Company
- Fulfillment
- Logistics
- E-Commerce
- Warehouse Management
- Shipping
- Brazil
token_bound: false
token_urls: []
---
