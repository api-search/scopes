---
api_specs:
- filename: databison-io-openapi-generated.yml
  format: yaml
  label: Data Bison API
  slug: data-bison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databison-io/openapi/_ae-authored/databison-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://databison.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Data Bison Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Data Bison publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Data Bison API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Data Bison
provider_slug: databison-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the Data Bison MCP server at https://databison.io/mcp (the only scope advertised in scopes_supported).
  flows: []
  scope: mcp
slug: databison-io-scopes
source_filename: databison-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://databison.io/.well-known/oauth-protected-resource\n- https://databison.io/.well-known/oauth-authorization-server\ndocs: https://databison.io/mcp-server\nscopes:\n- name: mcp\n  description: Access to the Data Bison MCP server at https://databison.io/mcp (the only scope advertised in scopes_supported).\n  resource: https://databison.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/databison-io/scopes/databison-io-scopes.yml
summary_line: 1 scope
tags:
- B2B Data
- Contact Data
- Lead Generation
- Sales Intelligence
- Email Finder
- MCP
- Company
token_bound: false
token_urls: []
---
