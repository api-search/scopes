---
api_specs:
- filename: fingerly-io-client-api-api-openapi.yml
  format: yaml
  label: Fingerly Client API
  slug: fingerly-io-client-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerly-io/openapi/fingerly-io-client-api-api-openapi.yml
- filename: fingerly-io-management-api-api-openapi.yml
  format: yaml
  label: Fingerly Management API
  slug: fingerly-io-management-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerly-io/openapi/fingerly-io-management-api-api-openapi.yml
- filename: fingerly-io-server-api-api-openapi.yml
  format: yaml
  label: Fingerly Server API
  slug: fingerly-io-server-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerly-io/openapi/fingerly-io-server-api-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.fingerly.io/docs/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Fingerly Scopes
name_suffix: OAuth Scopes
note: OAuth applies only to the MCP server; the REST API uses x-api-key keys (public, secret, proxy, management).
oauth_evidence: true
overview: 'Fingerly publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fingerly API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fingerly
provider_slug: fingerly-io
schemes: []
scope_count: 1
scope_names:
- read
scopes:
- description: 'Read-only access to one chosen organization over MCP: it cannot change settings, create keys or delete anything, and it cannot see secret keys.'
  flows: []
  scope: read
slug: fingerly-io-scopes
source_filename: fingerly-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Fingerly OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://mcp.fingerly.io/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.fingerly.io/docs/mcp-server\nnote: OAuth applies only to the MCP server; the REST API uses x-api-key keys (public, secret, proxy, management).\nscopes:\n- name: read\n  description: 'Read-only access to one chosen organization over MCP: it cannot change settings, create keys or delete anything,\n    and it cannot see secret keys.'\n  applies_to: https://mcp.fingerly.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/fingerly-io/scopes/fingerly-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Device Fingerprinting
- Fraud Prevention
- Bot Detection
- Device Intelligence
- AI Agent Detection
- Risk Scoring
- MCP
token_bound: false
token_urls: []
---
