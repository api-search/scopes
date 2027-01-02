---
api_specs:
- filename: docquery-io-example-customers-api-openapi.yml
  format: yaml
  label: DocQuery Example Customers API
  slug: docquery-io-example-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-example-customers-api-openapi.yml
- filename: docquery-io-example-invoices-api-openapi.yml
  format: yaml
  label: DocQuery Example Invoices API
  slug: docquery-io-example-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-example-invoices-api-openapi.yml
- filename: docquery-io-schema-api-openapi.yml
  format: yaml
  label: DocQuery Schema API
  slug: docquery-io-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-schema-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docquery.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: DocQuery Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the MCP server for hosted clients only; REST and GraphQL use the workspace API key.
oauth_evidence: true
overview: 'DocQuery publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the DocQuery API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DocQuery
provider_slug: docquery-io
schemes: []
scope_count: 1
scope_names:
- mcp:read
scopes:
- description: Read-only access to the tables of one workspace the user approves, via the MCP server. The connector cannot create, change, or delete data.
  flows: []
  scope: mcp:read
slug: docquery-io-scopes
source_filename: docquery-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://docquery.io/.well-known/oauth-authorization-server\n- https://docquery.io/.well-known/oauth-protected-resource\ndocs: https://docquery.io/mcp-server\nscopes:\n- name: mcp:read\n  description: Read-only access to the tables of one workspace the user approves, via the MCP server. The connector cannot create, change, or delete data.\n  applies_to: https://docquery.io/api/v1/mcp\nnote: OAuth applies to the MCP server for hosted clients only; REST and GraphQL use the workspace API key.\n"
source_yaml_url: https://artifacts.apis.io/docquery-io/scopes/docquery-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Document Extraction
- Spreadsheets
- PDF
- REST
- GraphQL
- MCP
- Airtable
- Excel
- AI Agents
token_bound: false
token_urls: []
---
