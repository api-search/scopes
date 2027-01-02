---
api_specs:
- filename: hotelgex-es-openapi-generated.yml
  format: yaml
  label: HotelGEX REST API v1
  slug: hotelgex-rest-api-v1
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelgex-es/openapi/_ae-authored/hotelgex-es-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://hotelgex.es/desarrolladores/#auth
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: HotelGEX Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'HotelGEX publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the HotelGEX API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HotelGEX
provider_slug: hotelgex-es
schemes: []
scope_count: 6
scope_names:
- setup:read
- setup:write
- bookings:read
- bookings:write
- ari:read
- hgx.read
scopes:
- description: Read hotel setup (room types, rooms, rate plans)
  flows: []
  scope: setup:read
- description: Preview and apply setup loads
  flows: []
  scope: setup:write
- description: Read bookings
  flows: []
  scope: bookings:read
- description: Create, update and cancel bookings
  flows: []
  scope: bookings:write
- description: Read availability, rates and restrictions
  flows: []
  scope: ari:read
- description: OAuth scope advertised by the panel MCP protected-resource metadata
  flows: []
  scope: hgx.read
slug: hotelgex-es-scopes
source_filename: hotelgex-es-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: HotelGEX scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://hotelgex.es/desarrolladores/ ; https://app.hotelgex.es/.well-known/oauth-protected-resource\ndocs: https://hotelgex.es/desarrolladores/#auth\nscopes:\n- scope: setup:read\n  kind: api-key-scope\n  description: Read hotel setup (room types, rooms, rate plans)\n- scope: setup:write\n  kind: api-key-scope\n  description: Preview and apply setup loads\n- scope: bookings:read\n  kind: api-key-scope\n  description: Read bookings\n- scope: bookings:write\n  kind: api-key-scope\n  description: Create, update and cancel bookings\n- scope: ari:read\n  kind: api-key-scope\n  description: Read availability, rates and restrictions\n- scope: hgx.read\n  kind: oauth2\n  description: OAuth scope advertised by the panel MCP protected-resource metadata\n  evidence: https://app.hotelgex.es/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/hotelgex-es/scopes/hotelgex-es-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Hotels
- Hospitality
- Booking Engine
- Property Management
- Channel Manager
- A2A
- MCP
- Travel
token_bound: false
token_urls: []
---
