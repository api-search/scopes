---
api_specs:
- filename: demopage-io-account-api-openapi.yml
  format: yaml
  label: DemoPage Account API
  slug: demopage-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-account-api-openapi.yml
- filename: demopage-io-connections-api-openapi.yml
  format: yaml
  label: DemoPage Connections API
  slug: demopage-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-connections-api-openapi.yml
- filename: demopage-io-d-api-openapi.yml
  format: yaml
  label: DemoPage D API
  slug: demopage-io-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-d-api-openapi.yml
- filename: demopage-io-demos-api-openapi.yml
  format: yaml
  label: DemoPage Demos API
  slug: demopage-io-demos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-demos-api-openapi.yml
- filename: demopage-io-events-api-openapi.yml
  format: yaml
  label: DemoPage Events API
  slug: demopage-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-events-api-openapi.yml
- filename: demopage-io-leads-api-openapi.yml
  format: yaml
  label: DemoPage Leads API
  slug: demopage-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-leads-api-openapi.yml
- filename: demopage-io-mcp-api-openapi.yml
  format: yaml
  label: DemoPage MCP API
  slug: demopage-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-mcp-api-openapi.yml
- filename: demopage-io-members-api-openapi.yml
  format: yaml
  label: DemoPage Members API
  slug: demopage-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-members-api-openapi.yml
authorization_urls: []
description: ''
docs: https://demopage.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: DemoPage Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only http bearer schemes; OAuth 2.1 is documented for the vendor MCP server (https://app.demopage.io/mcp) and agent email sign-in, with a single scope.
oauth_evidence: true
overview: 'DemoPage publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the DemoPage API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DemoPage
provider_slug: demopage-io
schemes: []
scope_count: 1
scope_names:
- demopage
scopes:
- description: The only documented OAuth scope; granted to MCP clients via Sign in with DemoPage (authorization code + PKCE S256) and to agent email sign-in access tokens (1 hour).
  flows: []
  scope: demopage
slug: demopage-io-scopes
source_filename: demopage-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://demopage.io/auth.md\ndocs: https://demopage.io/auth.md\nnote: The OpenAPI declares only http bearer schemes; OAuth 2.1 is documented for the vendor MCP server (https://app.demopage.io/mcp) and agent email sign-in, with a single scope.\nscopes:\n- name: demopage\n  description: The only documented OAuth scope; granted to MCP clients via Sign in with DemoPage (authorization code + PKCE S256) and to agent email sign-in access tokens (1 hour).\n  applies_to: https://app.demopage.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/demopage-io/scopes/demopage-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Agents
- Product Demos
- Sales
- Lead Generation
- Software-as-a-Service
- MCP
token_bound: false
token_urls: []
---
