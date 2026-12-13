---
api_specs:
- filename: totalparks-com-au-auth-api-openapi.yml
  format: yaml
  label: Total Parks Auth API
  slug: totalparks-com-au-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-auth-api-openapi.yml
- filename: totalparks-com-au-availability-api-openapi.yml
  format: yaml
  label: Total Parks Availability API
  slug: totalparks-com-au-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-availability-api-openapi.yml
- filename: totalparks-com-au-bookings-api-openapi.yml
  format: yaml
  label: Total Parks Bookings API
  slug: totalparks-com-au-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-bookings-api-openapi.yml
- filename: totalparks-com-au-carts-api-openapi.yml
  format: yaml
  label: Total Parks Carts API
  slug: totalparks-com-au-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-carts-api-openapi.yml
- filename: totalparks-com-au-embed-integrators-api-openapi.yml
  format: yaml
  label: Total Parks Embed Integrators API
  slug: totalparks-com-au-embed-integrators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-embed-integrators-api-openapi.yml
- filename: totalparks-com-au-health-api-openapi.yml
  format: yaml
  label: Total Parks Health API
  slug: totalparks-com-au-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-health-api-openapi.yml
- filename: totalparks-com-au-oauth-api-openapi.yml
  format: yaml
  label: Total Parks OAuth API
  slug: totalparks-com-au-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-oauth-api-openapi.yml
- filename: totalparks-com-au-park-claim-requests-api-openapi.yml
  format: yaml
  label: Total Parks Park Claim Requests API
  slug: totalparks-com-au-park-claim-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-park-claim-requests-api-openapi.yml
- filename: totalparks-com-au-property-features-api-openapi.yml
  format: yaml
  label: Total Parks Property Features API
  slug: totalparks-com-au-property-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-property-features-api-openapi.yml
- filename: totalparks-com-au-property-highlights-api-openapi.yml
  format: yaml
  label: Total Parks Property Highlights API
  slug: totalparks-com-au-property-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-property-highlights-api-openapi.yml
- filename: totalparks-com-au-property-images-api-openapi.yml
  format: yaml
  label: Total Parks Property Images API
  slug: totalparks-com-au-property-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-property-images-api-openapi.yml
- filename: totalparks-com-au-property-managements-api-openapi.yml
  format: yaml
  label: Total Parks Property Managements API
  slug: totalparks-com-au-property-managements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-property-managements-api-openapi.yml
- filename: totalparks-com-au-propertys-api-openapi.yml
  format: yaml
  label: Total Parks Propertys API
  slug: totalparks-com-au-propertys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-propertys-api-openapi.yml
- filename: totalparks-com-au-tokens-api-openapi.yml
  format: yaml
  label: Total Parks Tokens API
  slug: totalparks-com-au-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-tokens-api-openapi.yml
- filename: totalparks-com-au-trips-api-openapi.yml
  format: yaml
  label: Total Parks Trips API
  slug: totalparks-com-au-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-trips-api-openapi.yml
- filename: totalparks-com-au-well-known-api-openapi.yml
  format: yaml
  label: Total Parks .well Known API
  slug: totalparks-com-au-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-well-known-api-openapi.yml
authorization_urls:
- https://api.totalparks.com.au/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Total Parks Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Total Parks publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Total Parks API on a user''s behalf.


  Tokens are issued from https://api.totalparks.com.au/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Total Parks
provider_slug: totalparks-com-au
schemes:
- description: 'OAuth 2.0 Authorization Code flow. PKCE with S256 is required. Authorization server metadata (RFC 8414): https://api.totalparks.com.au/.well-known/oauth-authorization-server. Protected resource metadata (RFC 9728): https://api.totalparks.com.au/.well-known/oauth-protected-resource. Request only the scopes the operation lists.'
  flows:
  - authorizationUrl: https://api.totalparks.com.au/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.totalparks.com.au/oauth/token
  name: oauth2
  source: openapi/totalparks-com-au-openapi.json
scope_count: 6
scope_names:
- bookings:read
- carts:write
- mcp:read
- tokens:manage
- trips:read
- trips:write
scopes:
- description: View your booking history and booking details
  flows:
  - authorizationCode
  scope: bookings:read
- description: Create, modify, prepare, and confirm carts on your behalf
  flows:
  - authorizationCode
  scope: carts:write
- description: Read public Total Parks MCP property facts and stay assessments
  flows:
  - authorizationCode
  scope: mcp:read
- description: Create, list, rename, and revoke your personal access tokens
  flows:
  - authorizationCode
  scope: tokens:manage
- description: View your saved trips
  flows:
  - authorizationCode
  scope: trips:read
- description: Create, change, and delete your saved trips
  flows:
  - authorizationCode
  scope: trips:write
slug: totalparks-com-au-scopes
source_filename: totalparks-com-au-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/totalparks-com-au-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/totalparks-com-au-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.totalparks.com.au/oauth/authorize\n    tokenUrl: https://api.totalparks.com.au/oauth/token\n  description: 'OAuth 2.0 Authorization Code flow. PKCE with S256 is required. Authorization\n    server metadata (RFC 8414): https://api.totalparks.com.au/.well-known/oauth-authorization-server.\n    Protected resource metadata (RFC 9728): https://api.totalparks.com.au/.well-known/oauth-protected-resource.\n    Request only the scopes the operation lists.'\nscopes:\n- scope: bookings:read\n  description: View your booking history and booking details\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/totalparks-com-au-openapi.json\n- scope: carts:write\n  description: Create, modify, prepare, and confirm carts on your behalf\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/totalparks-com-au-openapi.json\n- scope: mcp:read\n  description: Read public Total Parks MCP property facts and stay assessments\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/totalparks-com-au-openapi.json\n- scope: tokens:manage\n  description: Create, list, rename, and revoke your personal access tokens\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/totalparks-com-au-openapi.json\n- scope: trips:read\n  description: View your saved trips\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/totalparks-com-au-openapi.json\n- scope: trips:write\n  description: Create, change, and delete your saved trips\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/totalparks-com-au-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/totalparks-com-au/scopes/totalparks-com-au-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Holiday Parks
- Caravan Parks
- Pet Friendly
token_bound: false
token_urls:
- https://api.totalparks.com.au/oauth/token
---
