---
api_specs:
- filename: staticbox-co-billing-api-openapi.yml
  format: yaml
  label: StaticBox Billing API
  slug: staticbox-co-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-billing-api-openapi.yml
- filename: staticbox-co-browser-api-openapi.yml
  format: yaml
  label: StaticBox Browser API
  slug: staticbox-co-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-browser-api-openapi.yml
- filename: staticbox-co-start-api-openapi.yml
  format: yaml
  label: StaticBox Start API
  slug: staticbox-co-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-start-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: StaticBox Scopes
name_suffix: OAuth Scopes
note: The provider advertises scope names only; it publishes no scope reference.
oauth_evidence: true
overview: 'StaticBox publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the StaticBox API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: StaticBox
provider_slug: staticbox-co
schemes: []
scope_count: 2
scope_names:
- browser
- staging
scopes:
- description: Scope advertised for the StaticBox browser MCP server
  flows: []
  scope: browser
- description: Scope advertised for the StaticBox Staging Checks MCP server
  flows: []
  scope: staging
slug: staticbox-co-scopes
source_filename: staticbox-co-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://staticbox.co/.well-known/oauth-authorization-server\n- https://staticbox.co/.well-known/oauth-protected-resource/staging/mcp\nscopes:\n- scope: browser\n  description: Scope advertised for the StaticBox browser MCP server\n  resource: https://staticbox.co/mcp\n- scope: staging\n  description: Scope advertised for the StaticBox Staging Checks MCP server\n  resource: https://staticbox.co/staging/mcp\nnote: The provider advertises scope names only; it publishes no scope reference.\n"
source_yaml_url: https://artifacts.apis.io/staticbox-co/scopes/staticbox-co-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Browser
- Automation
- AI Agents
- Cloud
token_bound: false
token_urls: []
---
