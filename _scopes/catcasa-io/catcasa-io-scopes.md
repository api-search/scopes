---
api_specs:
- filename: catcasa-io-agent-api-openapi.yml
  format: yaml
  label: CatCasa Agent API
  slug: catcasa-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catcasa-io/openapi/catcasa-io-agent-api-openapi.yml
authorization_urls: []
description: ''
docs: https://catcasa.io/.well-known/oauth-protected-resource/api/agent/v1/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CatCasa Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only an http bearer scheme; the scope is published in the RFC 8414 authorization-server metadata and RFC 9728 protected-resource metadata (scopes_supported).
oauth_evidence: true
overview: 'CatCasa publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the CatCasa API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CatCasa
provider_slug: catcasa-io
schemes: []
scope_count: 1
scope_names:
- rentals:read
scopes:
- description: Read access to CatCasa rental tools (resolve place, search listings, get listing, check availability, compare listings, find best stays).
  flows: []
  scope: rentals:read
slug: catcasa-io-scopes
source_filename: catcasa-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://catcasa.io/.well-known/oauth-authorization-server\ndocs: https://catcasa.io/.well-known/oauth-protected-resource/api/agent/v1/mcp\nnote: The OpenAPI declares only an http bearer scheme; the scope is published in the RFC 8414 authorization-server metadata and RFC 9728 protected-resource metadata (scopes_supported).\nscopes:\n- name: rentals:read\n  description: Read access to CatCasa rental tools (resolve place, search listings, get listing, check availability, compare listings, find best stays).\n  operations: [resolve_place, search_listings, replay_search_listings, get_listing, check_availability, compare_listings, find_best_stays, replay_find_best_stays]\n"
source_yaml_url: https://artifacts.apis.io/catcasa-io/scopes/catcasa-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Real Estate
- Rentals
- Housing
- Student Housing
- Travel
- Search
- MCP
- AI Agents
token_bound: false
token_urls: []
---
