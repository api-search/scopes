---
api_specs:
- filename: appsigma-io-applications-api-openapi.yml
  format: yaml
  label: AppSigma Applications API
  slug: appsigma-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-applications-api-openapi.yml
- filename: appsigma-io-charts-api-openapi.yml
  format: yaml
  label: AppSigma Charts API
  slug: appsigma-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-charts-api-openapi.yml
- filename: appsigma-io-developers-api-openapi.yml
  format: yaml
  label: AppSigma Developers API
  slug: appsigma-io-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-developers-api-openapi.yml
- filename: appsigma-io-editorialitems-api-openapi.yml
  format: yaml
  label: AppSigma Editorial Items API
  slug: appsigma-io-editorialitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-editorialitems-api-openapi.yml
- filename: appsigma-io-events-api-openapi.yml
  format: yaml
  label: AppSigma Events API
  slug: appsigma-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-events-api-openapi.yml
- filename: appsigma-io-search-api-openapi.yml
  format: yaml
  label: AppSigma Search API
  slug: appsigma-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-search-api-openapi.yml
- filename: appsigma-io-usage-api-openapi.yml
  format: yaml
  label: AppSigma Usage API
  slug: appsigma-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-usage-api-openapi.yml
authorization_urls: []
description: ''
docs: https://appsigma.io/app-store-mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AppSigma Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares no oauth2 scheme (API key / bearer key). These scopes are published in AppSigma's OAuth authorization-server and protected-resource metadata and govern the two MCP servers.
oauth_evidence: true
overview: 'AppSigma publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AppSigma API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AppSigma
provider_slug: appsigma-io
schemes: []
scope_count: 4
scope_names:
- mcp:use
- mcp:account
- openid
- email
scopes:
- description: Access to the App Store data MCP server (resource https://api.appsigma.io).
  flows: []
  scope: mcp:use
- description: Access to the Account MCP server (resource https://appsigma.io/mcp) for your organization's tracked apps.
  flows: []
  scope: mcp:account
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Email address of the approving user.
  flows: []
  scope: email
slug: appsigma-io-scopes
source_filename: appsigma-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://appsigma.io/.well-known/oauth-authorization-server\ndocs: https://appsigma.io/app-store-mcp\nnote: The REST OpenAPI declares no oauth2 scheme (API key / bearer key). These scopes are published in AppSigma's\n  OAuth authorization-server and protected-resource metadata and govern the two MCP servers.\nscopes:\n- name: mcp:use\n  description: Access to the App Store data MCP server (resource https://api.appsigma.io).\n  source: https://api.appsigma.io/.well-known/oauth-protected-resource\n- name: mcp:account\n  description: Access to the Account MCP server (resource https://appsigma.io/mcp) for your organization's tracked\n    apps.\n  source: https://appsigma.io/.well-known/oauth-protected-resource\n- name: openid\n  description: OpenID Connect sign-in.\n  source: https://appsigma.io/.well-known/oauth-authorization-server\n- name: email\n  description: Email address of the approving user.\n  source: https://appsigma.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/appsigma-io/scopes/appsigma-io-scopes.yml
summary_line: 4 scopes
tags:
- ASO
- App Store Analytics
- Keyword Tracking
- Review Insights
- Chart Tracking
- AI Agents
token_bound: false
token_urls: []
---
