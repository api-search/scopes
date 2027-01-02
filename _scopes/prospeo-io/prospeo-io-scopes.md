---
api_specs:
- filename: prospeo-io-openapi-generated.yml
  format: yaml
  label: Prospeo REST API
  slug: prospeo-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospeo-io/openapi/_ae-authored/prospeo-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://prospeo.io/api-docs/mcp-authentication
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Prospeo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Prospeo publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Prospeo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Prospeo
provider_slug: prospeo-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the Prospeo MCP server on behalf of the approving account (the only value in scopes_supported).
  flows: []
  scope: mcp
slug: prospeo-io-scopes
source_filename: prospeo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.prospeo.io/.well-known/oauth-authorization-server\ndocs: https://prospeo.io/api-docs/mcp-authentication\napplies_to: hosted MCP server OAuth 2.0\nscopes:\n- name: mcp\n  description: Access to the Prospeo MCP server on behalf of the approving account (the only value in scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/prospeo-io/scopes/prospeo-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- B2B Data
- Data Enrichment
- Email Finder
- Lead Generation
- Sales Intelligence
- MCP
token_bound: false
token_urls: []
---
