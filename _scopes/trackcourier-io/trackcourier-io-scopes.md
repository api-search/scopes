---
api_specs:
- filename: trackcourier-io-couriers-api-openapi.yml
  format: yaml
  label: TrackCourier.io Couriers API
  slug: trackcourier-io-couriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-couriers-api-openapi.yml
- filename: trackcourier-io-tracking-api-openapi.yml
  format: yaml
  label: TrackCourier.io Tracking API
  slug: trackcourier-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-tracking-api-openapi.yml
- filename: trackcourier-io-webhooks-api-openapi.yml
  format: yaml
  label: TrackCourier.io Webhooks API
  slug: trackcourier-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: TrackCourier.io Scopes
name_suffix: OAuth Scopes
note: One scope, for the MCP server. The REST API uses an API key and has no scopes. No scope description is published.
oauth_evidence: true
overview: 'TrackCourier.io publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the TrackCourier.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TrackCourier.io
provider_slug: trackcourier-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: ''
  flows: []
  scope: mcp
slug: trackcourier-io-scopes
source_filename: trackcourier-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.trackcourier.io/.well-known/oauth-authorization-server\n- https://api.trackcourier.io/.well-known/oauth-protected-resource/mcp\nscopes:\n- scope: mcp\n  name: mcp\n  description: null\n  surface: MCP server\nnote: One scope, for the MCP server. The REST API uses an API key and has no scopes. No scope description is published.\n"
source_yaml_url: https://artifacts.apis.io/trackcourier-io/scopes/trackcourier-io-scopes.yml
summary_line: 1 scope
tags:
- Shipment Tracking
- Tracking API
- Logistics
- Tracking History
- Couriers
- Proof of Delivery
- Webhook
- India
token_bound: false
token_urls: []
---
