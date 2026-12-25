---
api_specs:
- filename: googlemapsapi-io-b2b-contact-enrichment-api-openapi.yml
  format: yaml
  label: PlacesData B2B Contact Enrichment API
  slug: googlemapsapi-io-b2b-contact-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-b2b-contact-enrichment-api-openapi.yml
- filename: googlemapsapi-io-business-details-media-api-openapi.yml
  format: yaml
  label: PlacesData Business Details & Media API
  slug: googlemapsapi-io-business-details-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-business-details-media-api-openapi.yml
- filename: googlemapsapi-io-geocoding-autocomplete-api-openapi.yml
  format: yaml
  label: PlacesData Geocoding & Autocomplete API
  slug: googlemapsapi-io-geocoding-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-geocoding-autocomplete-api-openapi.yml
- filename: googlemapsapi-io-place-search-discovery-api-openapi.yml
  format: yaml
  label: PlacesData Place Search & Discovery API
  slug: googlemapsapi-io-place-search-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/googlemapsapi-io/openapi/googlemapsapi-io-place-search-discovery-api-openapi.yml
authorization_urls: []
description: ''
docs: https://placesdataapi.com/llms-full.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PlacesData Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares no oauth2 scheme (derive-oauth-scopes.py found none). The docs document one OAuth 2.1 scope, for the remote MCP connector only.
oauth_evidence: true
overview: 'PlacesData publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the PlacesData API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PlacesData
provider_slug: googlemapsapi-io
schemes: []
scope_count: 1
scope_names:
- mcp:tools:read
scopes:
- description: Read-only scope granted by the 1-Click OAuth 2.1 DCR + PKCE S256 connector at https://mcp.placesdataapi.com/v1/mcp.
  flows: []
  scope: mcp:tools:read
slug: googlemapsapi-io-scopes
source_filename: googlemapsapi-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://placesdataapi.com/llms-full.txt\ndocs: https://placesdataapi.com/llms-full.txt\nnote: The OpenAPI declares no oauth2 scheme (derive-oauth-scopes.py found none). The docs document one OAuth 2.1 scope, for the remote MCP connector only.\nscopes:\n- name: mcp:tools:read\n  description: Read-only scope granted by the 1-Click OAuth 2.1 DCR + PKCE S256 connector at https://mcp.placesdataapi.com/v1/mcp.\n  applies_to: MCP connector (https://mcp.placesdataapi.com/v1/mcp)\n"
source_yaml_url: https://artifacts.apis.io/googlemapsapi-io/scopes/googlemapsapi-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Google Maps
- Places
- Local Business Data
- Reviews
- Lead Generation
- Geocoding
- MCP
token_bound: false
token_urls: []
---
