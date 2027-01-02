---
api_specs:
- filename: google-places-places-api-openapi.yml
  format: yaml
  label: Google Places API
  slug: google-places-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-places/openapi/google-places-places-api-openapi.yml
- filename: google-places-search-api-openapi.yml
  format: yaml
  label: Google Places Search API
  slug: google-places-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-places/openapi/google-places-search-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/v2/auth
description: ''
docs: https://developers.google.com/maps/documentation/places/web-service/get-api-key
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Google Places Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Places publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Places API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Places
provider_slug: google-places
schemes:
- description: OAuth 2.0 bearer token authorization for the Google Maps Platform.
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: OAuth2
  source: openapi/openapi.yml
scope_count: 2
scope_names:
- https://www.googleapis.com/auth/maps-platform.places
- https://www.googleapis.com/auth/cloud-platform
scopes:
- description: Access the Places API
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/maps-platform.places
- description: Scope used in the docs OAuth example (gcloud application-default token) for Places API (New).
  flows: []
  scope: https://www.googleapis.com/auth/cloud-platform
slug: google-places-scopes
source_filename: google-places-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.google.com/maps/documentation/places/web-service/get-api-key\nschemes:\n- name: OAuth2\n  source: openapi/openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n  description: OAuth 2.0 bearer token authorization for the Google Maps Platform.\nscopes:\n- scope: https://www.googleapis.com/auth/maps-platform.places\n  description: Access the Places API\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.yml\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: Scope used in the docs OAuth example (gcloud application-default token) for Places API (New).\n  sources:\n  - https://developers.google.com/maps/documentation/places/web-service/get-api-key\ndocs: https://developers.google.com/maps/documentation/places/web-service/get-api-key\nderived_from: openapi/openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-places/scopes/google-places-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Restaurant
- Geolocation
- Google
- Location
- Maps
- Places
- Points of Interest
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
