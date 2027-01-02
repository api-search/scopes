---
api_specs:
- filename: docmake-io-openapi-generated.yml
  format: yaml
  label: DocMake API
  slug: docmake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docmake-io/openapi/_ae-authored/docmake-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docmake.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: DocMake Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'DocMake publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the DocMake API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DocMake
provider_slug: docmake-io
schemes: []
scope_count: 1
scope_names:
- mcp:use
scopes:
- description: Use the DocMake MCP tools in the one workspace the person picked when allowing the connection.
  flows: []
  scope: mcp:use
slug: docmake-io-scopes
source_filename: docmake-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.docmake.io/.well-known/oauth-protected-resource\n- https://app.docmake.io/.well-known/oauth-authorization-server\ndocs: https://docmake.io/mcp\napplies_to: Hosted MCP server (https://app.docmake.io/mcp/v1); the REST API uses dm_ bearer keys without scopes\nscopes:\n- name: mcp:use\n  description: Use the DocMake MCP tools in the one workspace the person picked when allowing the connection.\n"
source_yaml_url: https://artifacts.apis.io/docmake-io/scopes/docmake-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Document Generation
- PDF
- DOCX
- Templates
- MCP
- Documents
token_bound: false
token_urls: []
---
