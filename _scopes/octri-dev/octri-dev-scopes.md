---
api_specs:
- filename: octri-dev-changelog-api-openapi.yml
  format: yaml
  label: Octri Changelog API
  slug: octri-dev-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-changelog-api-openapi.yml
- filename: octri-dev-docs-api-openapi.yml
  format: yaml
  label: Octri Docs API
  slug: octri-dev-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-docs-api-openapi.yml
- filename: octri-dev-github-api-openapi.yml
  format: yaml
  label: Octri GitHub API
  slug: octri-dev-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-github-api-openapi.yml
- filename: octri-dev-mcp-api-openapi.yml
  format: yaml
  label: Octri MCP API
  slug: octri-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-mcp-api-openapi.yml
- filename: octri-dev-meta-api-openapi.yml
  format: yaml
  label: Octri Meta API
  slug: octri-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-meta-api-openapi.yml
- filename: octri-dev-monitoring-api-openapi.yml
  format: yaml
  label: Octri Monitoring API
  slug: octri-dev-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-monitoring-api-openapi.yml
- filename: octri-dev-projects-api-openapi.yml
  format: yaml
  label: Octri Projects API
  slug: octri-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-projects-api-openapi.yml
- filename: octri-dev-sdk-api-openapi.yml
  format: yaml
  label: Octri SDK API
  slug: octri-dev-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-sdk-api-openapi.yml
- filename: octri-dev-specs-api-openapi.yml
  format: yaml
  label: Octri Specs API
  slug: octri-dev-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-specs-api-openapi.yml
- filename: octri-dev-status-page-api-openapi.yml
  format: yaml
  label: Octri Status Page API
  slug: octri-dev-status-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-status-page-api-openapi.yml
- filename: octri-dev-webhooks-api-openapi.yml
  format: yaml
  label: Octri Webhooks API
  slug: octri-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octri-dev/openapi/octri-dev-webhooks-api-openapi.yml
authorization_urls: []
description: OAuth scopes on Octri's hosted MCP server. The REST API authenticates with an API key and declares no OAuth scopes.
docs: https://octri.dev/developers/mcp/get-started/hosted
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Octri Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Octri publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Octri API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Octri
provider_slug: octri-dev
schemes: []
scope_count: 3
scope_names:
- docs:read
- tools:read
- tools:write
scopes:
- description: The documentation tools
  flows: []
  scope: docs:read
- description: Every tool that only reads
  flows: []
  scope: tools:read
- description: Every tool, including the ones that change data
  flows: []
  scope: tools:write
slug: octri-dev-scopes
source_filename: octri-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://octri.dev/developers/mcp/get-started/hosted\n- https://mcp.octri.dev/.well-known/oauth-protected-resource/mcp\ndocs: https://octri.dev/developers/mcp/get-started/hosted\ndescription: OAuth scopes on Octri's hosted MCP server. The REST API authenticates with an API key and declares no OAuth scopes.\nscopes:\n- scope: docs:read\n  description: The documentation tools\n- scope: tools:read\n  description: Every tool that only reads\n- scope: tools:write\n  description: Every tool, including the ones that change data\n"
source_yaml_url: https://artifacts.apis.io/octri-dev/scopes/octri-dev-scopes.yml
summary_line: 3 scopes
tags:
- Company
- OpenAPI
- Documentation
- SDK
- Monitoring
- MCP
- API Tooling
- API Documentation
- SDK Generation
- API Monitoring
- SDK Monitoring
token_bound: false
token_urls: []
---
