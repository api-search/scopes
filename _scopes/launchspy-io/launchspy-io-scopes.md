---
api_specs:
- filename: launchspy-io-ads-api-openapi.yml
  format: yaml
  label: LaunchSpy Ads API
  slug: launchspy-io-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-ads-api-openapi.yml
- filename: launchspy-io-analysis-api-openapi.yml
  format: yaml
  label: LaunchSpy Analysis API
  slug: launchspy-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-analysis-api-openapi.yml
- filename: launchspy-io-creators-api-openapi.yml
  format: yaml
  label: LaunchSpy Creators API
  slug: launchspy-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-creators-api-openapi.yml
- filename: launchspy-io-funnels-api-openapi.yml
  format: yaml
  label: LaunchSpy Funnels API
  slug: launchspy-io-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-funnels-api-openapi.yml
- filename: launchspy-io-markets-api-openapi.yml
  format: yaml
  label: LaunchSpy Markets API
  slug: launchspy-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchspy-io/openapi/launchspy-io-markets-api-openapi.yml
authorization_urls: []
description: ''
docs: https://launchspy.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: LaunchSpy Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LaunchSpy publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the LaunchSpy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LaunchSpy
provider_slug: launchspy-io
schemes: []
scope_count: 1
scope_names:
- mcp:read
scopes:
- description: Read access to the LaunchSpy MCP tools (all tools are read-only). Listed in scopes_supported of both the protected-resource and authorization-server metadata.
  flows: []
  scope: mcp:read
slug: launchspy-io-scopes
source_filename: launchspy-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://launchspy.io/.well-known/oauth-authorization-server\ndocs: https://launchspy.io/mcp\napplies_to: MCP server https://launchspy.io/api/mcp (the REST API uses lsk_ API keys, not OAuth)\nscopes:\n- name: mcp:read\n  description: Read access to the LaunchSpy MCP tools (all tools are read-only). Listed in scopes_supported of both the protected-resource and authorization-server metadata.\n  evidence:\n  - https://launchspy.io/.well-known/oauth-protected-resource\n  - https://launchspy.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/launchspy-io/scopes/launchspy-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Advertising
- Ad Intelligence
- Competitive Intelligence
- Marketing
- Creator Economy
- Funnels
- MCP
token_bound: false
token_urls: []
---
