---
api_specs:
- filename: fincatch-io-account-api-openapi.yml
  format: yaml
  label: FinCatch Account API
  slug: fincatch-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-account-api-openapi.yml
- filename: fincatch-io-companies-api-openapi.yml
  format: yaml
  label: FinCatch Companies API
  slug: fincatch-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-companies-api-openapi.yml
- filename: fincatch-io-corpus-api-openapi.yml
  format: yaml
  label: FinCatch Corpus API
  slug: fincatch-io-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-corpus-api-openapi.yml
- filename: fincatch-io-events-api-openapi.yml
  format: yaml
  label: FinCatch Events API
  slug: fincatch-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-events-api-openapi.yml
- filename: fincatch-io-graph-api-openapi.yml
  format: yaml
  label: FinCatch Graph API
  slug: fincatch-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-graph-api-openapi.yml
- filename: fincatch-io-meta-api-openapi.yml
  format: yaml
  label: FinCatch Meta API
  slug: fincatch-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-meta-api-openapi.yml
- filename: fincatch-io-resolve-api-openapi.yml
  format: yaml
  label: FinCatch Resolve API
  slug: fincatch-io-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-resolve-api-openapi.yml
- filename: fincatch-io-scenarios-api-openapi.yml
  format: yaml
  label: FinCatch Scenarios API
  slug: fincatch-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-scenarios-api-openapi.yml
- filename: fincatch-io-search-api-openapi.yml
  format: yaml
  label: FinCatch Search API
  slug: fincatch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-search-api-openapi.yml
- filename: fincatch-io-signals-api-openapi.yml
  format: yaml
  label: FinCatch Signals API
  slug: fincatch-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-signals-api-openapi.yml
- filename: fincatch-io-themes-api-openapi.yml
  format: yaml
  label: FinCatch Themes API
  slug: fincatch-io-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-themes-api-openapi.yml
- filename: fincatch-io-validation-api-openapi.yml
  format: yaml
  label: FinCatch Validation API
  slug: fincatch-io-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-validation-api-openapi.yml
- filename: fincatch-io-watchlist-api-openapi.yml
  format: yaml
  label: FinCatch Watchlist API
  slug: fincatch-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-watchlist-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: FinCatch Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares no oauth2 securityScheme (BearerAuth accepts an OAuth bearer token); scopes are read from the served OAuth metadata, with no published per-scope description.
oauth_evidence: true
overview: 'FinCatch publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FinCatch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FinCatch
provider_slug: fincatch-io
schemes: []
scope_count: 2
scope_names:
- research:read
- usage:read
scopes:
- description: Advertised in scopes_supported of the FinCatch authorization server and the MCP protected-resource metadata (resource_name "FinCatch research").
  flows: []
  scope: research:read
- description: Advertised in scopes_supported of the FinCatch authorization server and the MCP protected-resource metadata.
  flows: []
  scope: usage:read
slug: fincatch-io-scopes
source_filename: fincatch-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: FinCatch OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://api.fincatch.io/.well-known/oauth-authorization-server; https://api.fincatch.io/.well-known/oauth-protected-resource\nscopes:\n- name: research:read\n  description: Advertised in scopes_supported of the FinCatch authorization server and the MCP protected-resource metadata (resource_name \"FinCatch\n    research\").\n- name: usage:read\n  description: Advertised in scopes_supported of the FinCatch authorization server and the MCP protected-resource metadata.\nnote: The OpenAPI declares no oauth2 securityScheme (BearerAuth accepts an OAuth bearer token); scopes are read from the served OAuth metadata,\n  with no published per-scope description.\n"
source_yaml_url: https://artifacts.apis.io/fincatch-io/scopes/fincatch-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Financial Data
- Investment Research
- Knowledge Graph
- Market Intelligence
- MCP
- SEC Filings
- AI Agents
token_bound: false
token_urls: []
---
