---
api_specs:
- filename: photoproduct-io-job-api-openapi.yml
  format: yaml
  label: Photoproduct.io Job API
  slug: photoproduct-io-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-job-api-openapi.yml
- filename: photoproduct-io-mcp-api-openapi.yml
  format: yaml
  label: Photoproduct.io MCP API
  slug: photoproduct-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-mcp-api-openapi.yml
- filename: photoproduct-io-register-api-openapi.yml
  format: yaml
  label: Photoproduct.io Register API
  slug: photoproduct-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-register-api-openapi.yml
- filename: photoproduct-io-run-api-openapi.yml
  format: yaml
  label: Photoproduct.io Run API
  slug: photoproduct-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-run-api-openapi.yml
- filename: photoproduct-io-x402-api-openapi.yml
  format: yaml
  label: Photoproduct.io X402 API
  slug: photoproduct-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-x402-api-openapi.yml
- filename: photoproduct-io-top-up-api-openapi.yml
  format: yaml
  label: Photoproduct.io Top Up API
  slug: photoproduct-io-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-top-up-api-openapi.yml
authorization_urls: []
description: ''
docs: https://photoproduct.io/.well-known/oauth-authorization-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Photoproduct.io Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Photoproduct.io publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Photoproduct.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Photoproduct.io
provider_slug: photoproduct-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the Photoproduct MCP server on behalf of the signed-in account; each connected app spends only up to the daily credit limit the person sets when approving it (https://photoproduct.io/support).
  flows: []
  scope: mcp
slug: photoproduct-io-scopes
source_filename: photoproduct-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://photoproduct.io/.well-known/oauth-protected-resource and https://photoproduct.io/.well-known/oauth-authorization-server (scopes_supported)\ndocs: https://photoproduct.io/.well-known/oauth-authorization-server\nscopes:\n- name: mcp\n  description: Access to the Photoproduct MCP server on behalf of the signed-in account; each connected app spends only up to the daily credit limit the person sets when approving it (https://photoproduct.io/support).\n"
source_yaml_url: https://artifacts.apis.io/photoproduct-io/scopes/photoproduct-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- Image Generation
- Video Generation
- Audio
- Text-to-Speech
- MCP
- x402
- Agentic Payments
- Generative AI
token_bound: false
token_urls: []
---
