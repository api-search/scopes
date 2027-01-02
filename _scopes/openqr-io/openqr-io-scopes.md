---
api_specs:
- filename: openqr-io-files-api-openapi.yml
  format: yaml
  label: OpenQR.io Files API
  slug: openqr-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-files-api-openapi.yml
- filename: openqr-io-folders-api-openapi.yml
  format: yaml
  label: OpenQR.io Folders API
  slug: openqr-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-folders-api-openapi.yml
- filename: openqr-io-qr-codes-api-openapi.yml
  format: yaml
  label: OpenQR.io QR Codes API
  slug: openqr-io-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-qr-codes-api-openapi.yml
- filename: openqr-io-users-api-openapi.yml
  format: yaml
  label: OpenQR.io Users API
  slug: openqr-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.openqr.io/guides/mcp-other-clients.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: OpenQR.io Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'OpenQR.io publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the OpenQR.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OpenQR.io
provider_slug: openqr-io
schemes: []
scope_count: 1
scope_names:
- mcp:use
scopes:
- description: Access to the OpenQR MCP server as the user (QR codes and folders only; no billing, API keys or account settings). Default when a client sends no scope.
  flows: []
  scope: mcp:use
slug: openqr-io-scopes
source_filename: openqr-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: OpenQR.io OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.openqr.io/guides/mcp-other-clients.md\n- https://mcp.openqr.io/.well-known/oauth-authorization-server\ndocs: https://docs.openqr.io/guides/mcp-other-clients.md\napplies_to: MCP server (https://mcp.openqr.io/mcp); the REST API uses API keys only\nscopes:\n- name: mcp:use\n  description: Access to the OpenQR MCP server as the user (QR codes and folders only; no billing, API keys or account settings). Default when a client sends no scope.\n"
source_yaml_url: https://artifacts.apis.io/openqr-io/scopes/openqr-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- QR Codes
- Dynamic QR Codes
- Marketing
- Analytics
- MCP
- Link Management
token_bound: false
token_urls: []
---
