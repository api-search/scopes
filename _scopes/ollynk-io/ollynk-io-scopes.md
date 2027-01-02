---
api_specs:
- filename: ollynk-io-catalog-api-openapi.yml
  format: yaml
  label: Ollynk Catalog API
  slug: ollynk-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollynk-io/openapi/ollynk-io-catalog-api-openapi.yml
- filename: ollynk-io-crm-api-openapi.yml
  format: yaml
  label: Ollynk CRM API
  slug: ollynk-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ollynk-io/openapi/ollynk-io-crm-api-openapi.yml
authorization_urls: []
description: ''
docs: https://ollynk.io/en/developers/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ollynk Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Ollynk publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ollynk API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ollynk
provider_slug: ollynk-io
schemes: []
scope_count: 1
scope_names:
- mcp:use
scopes:
- description: Use the Ollynk MCP server on behalf of the signed-in user; the docs state the agent inherits the permissions of the Ollynk user who signs in.
  flows: []
  scope: mcp:use
slug: ollynk-io-scopes
source_filename: ollynk-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://admin.ollynk.io/.well-known/oauth-authorization-server\ndocs: https://ollynk.io/en/developers/\napi: Ollynk MCP Server\nscopes:\n- name: mcp:use\n  description: Use the Ollynk MCP server on behalf of the signed-in user; the docs state the agent inherits the permissions of the Ollynk user who signs in.\n  sources:\n  - https://admin.ollynk.io/.well-known/oauth-authorization-server\n  - https://admin.ollynk.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/ollynk-io/scopes/ollynk-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Fitness
- Wellness
- Booking
- Scheduling
- Membership
- Studio Management
- MCP
- Latin America
- Mexico
token_bound: false
token_urls: []
---
