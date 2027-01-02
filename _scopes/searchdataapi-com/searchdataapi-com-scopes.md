---
api_specs:
- filename: searchdataapi-com-bluesky-public-xrpc-api-openapi.yml
  format: yaml
  label: SearchData API Bluesky Public XRPC API
  slug: searchdataapi-com-bluesky-public-xrpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-bluesky-public-xrpc-api-openapi.yml
- filename: searchdataapi-com-duckduckgo-direct-api-openapi.yml
  format: yaml
  label: SearchData API DuckDuckGo Direct API
  slug: searchdataapi-com-duckduckgo-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-duckduckgo-direct-api-openapi.yml
- filename: searchdataapi-com-google-trends-api-openapi.yml
  format: yaml
  label: SearchData API Google Trends API
  slug: searchdataapi-com-google-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-google-trends-api-openapi.yml
- filename: searchdataapi-com-real-time-news-wire-api-openapi.yml
  format: yaml
  label: SearchData API Real-Time News Wire API
  slug: searchdataapi-com-real-time-news-wire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-real-time-news-wire-api-openapi.yml
- filename: searchdataapi-com-search-trends-velocity-api-openapi.yml
  format: yaml
  label: SearchData API Search Trends & Velocity API
  slug: searchdataapi-com-search-trends-velocity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-search-trends-velocity-api-openapi.yml
- filename: searchdataapi-com-typeahead-autocomplete-api-openapi.yml
  format: yaml
  label: SearchData API Typeahead Autocomplete API
  slug: searchdataapi-com-typeahead-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-typeahead-autocomplete-api-openapi.yml
- filename: searchdataapi-com-web-search-serp-api-openapi.yml
  format: yaml
  label: SearchData API Web Search & SERP API
  slug: searchdataapi-com-web-search-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-web-search-serp-api-openapi.yml
authorization_urls: []
description: ''
docs: https://searchdataapi.com/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: SearchData API Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares only apiKey (x-api-key) and http bearer schemes. OAuth 2.1 (authorization code + PKCE S256, dynamic client registration) applies to the remote MCP server; both the authorization-server metadata and the protected-resource document (https://api.searchdataapi.com/.well-known/oauth-protected-resource) list a single scope.
oauth_evidence: true
overview: 'SearchData API publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the SearchData API API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SearchData API
provider_slug: searchdataapi-com
schemes: []
scope_count: 1
scope_names:
- mcp:tools:read
scopes:
- description: Scope advertised in scopes_supported for the SearchData API Remote MCP Server (resource_name in the protected-resource document).
  flows: []
  scope: mcp:tools:read
slug: searchdataapi-com-scopes
source_filename: searchdataapi-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: SearchData API OAuth scopes\ngenerated: '2026-12-23'\nmethod: probed\nsource: https://api.searchdataapi.com/.well-known/oauth-authorization-server\ndocs: https://searchdataapi.com/mcp\nnote: The REST OpenAPI declares only apiKey (x-api-key) and http bearer schemes. OAuth 2.1 (authorization code + PKCE S256, dynamic client registration) applies to the remote MCP server; both the authorization-server metadata and the protected-resource document (https://api.searchdataapi.com/.well-known/oauth-protected-resource) list a single scope.\nauthorization_server: https://api.searchdataapi.com\nresource: https://api.searchdataapi.com/mcp\ngrant_types: [authorization_code, refresh_token]\nscopes:\n  - name: mcp:tools:read\n    description: Scope advertised in scopes_supported for the SearchData API Remote MCP Server (resource_name in the protected-resource document).\n    source: https://api.searchdataapi.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/searchdataapi-com/scopes/searchdataapi-com-scopes.yml
summary_line: 1 scope
tags:
- Search
- SERP
- Google Trends
- News
- Autocomplete
- MCP
- AI Agents
- RAG
- SEO
- x402
token_bound: false
token_urls: []
---
