---
api_specs:
- filename: sorted-travel-api-keys-api-openapi.yml
  format: yaml
  label: Sorted Travel Api Keys API
  slug: sorted-travel-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-api-keys-api-openapi.yml
- filename: sorted-travel-batch-api-openapi.yml
  format: yaml
  label: Sorted Travel Batch API
  slug: sorted-travel-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-batch-api-openapi.yml
- filename: sorted-travel-destinations-api-openapi.yml
  format: yaml
  label: Sorted Travel Destinations API
  slug: sorted-travel-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-destinations-api-openapi.yml
- filename: sorted-travel-jobs-api-openapi.yml
  format: yaml
  label: Sorted Travel Jobs API
  slug: sorted-travel-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-jobs-api-openapi.yml
- filename: sorted-travel-mcp-api-openapi.yml
  format: yaml
  label: Sorted Travel MCP API
  slug: sorted-travel-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-mcp-api-openapi.yml
- filename: sorted-travel-sandbox-api-openapi.yml
  format: yaml
  label: Sorted Travel Sandbox API
  slug: sorted-travel-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-sandbox-api-openapi.yml
- filename: sorted-travel-status-api-openapi.yml
  format: yaml
  label: Sorted Travel Status API
  slug: sorted-travel-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-travel/openapi/sorted-travel-status-api-openapi.yml
authorization_urls:
- https://sorted.travel/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Sorted Travel Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Sorted Travel publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sorted Travel API on a user''s behalf.


  Tokens are issued from https://sorted.travel/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sorted Travel
provider_slug: sorted-travel
schemes:
- description: 'OAuth 2.0 authorization code with PKCE. Destination MCP tools stay public. Tokens may only call get_profile_preferences and update_profile_preferences. Authorization server metadata: https://sorted.travel/.well-known/oauth-authorization-server (client_id_metadata_document_supported). Protected resource metadata: https://sorted.travel/.well-known/oauth-protected-resource/mcp.'
  flows:
  - authorizationUrl: https://sorted.travel/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://sorted.travel/oauth/token
  name: oauth2
  source: openapi/sorted-travel-openapi.json
scope_count: 4
scope_names:
- email
- openid
- profile.read
- profile.write
scopes:
- description: Verified account email via UserInfo (email and email_verified).
  flows:
  - authorizationCode
  scope: email
- description: OpenID Connect subject identifier (required for UserInfo).
  flows:
  - authorizationCode
  scope: openid
- description: Read saved traveler profile preferences.
  flows:
  - authorizationCode
  scope: profile.read
- description: Update saved traveler profile preferences. No bookings, messages, or account deletion.
  flows:
  - authorizationCode
  scope: profile.write
slug: sorted-travel-scopes
source_filename: sorted-travel-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: derived\nsource: openapi/sorted-travel-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/sorted-travel-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://sorted.travel/oauth/authorize\n    tokenUrl: https://sorted.travel/oauth/token\n  description: 'OAuth 2.0 authorization code with PKCE. Destination MCP tools stay public. Tokens\n    may only call get_profile_preferences and update_profile_preferences. Authorization server\n    metadata: https://sorted.travel/.well-known/oauth-authorization-server (client_id_metadata_document_supported).\n    Protected resource metadata: https://sorted.travel/.well-known/oauth-protected-resource/mcp.'\nscopes:\n- scope: email\n  description: Verified account email via UserInfo (email and email_verified).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sorted-travel-openapi.json\n- scope: openid\n  description: OpenID Connect subject identifier (required for\
  \ UserInfo).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sorted-travel-openapi.json\n- scope: profile.read\n  description: Read saved traveler profile preferences.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sorted-travel-openapi.json\n- scope: profile.write\n  description: Update saved traveler profile preferences. No bookings, messages, or account\n    deletion.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sorted-travel-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sorted-travel/scopes/sorted-travel-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Travel
- PersonalPlanner
- DestinationRanking
- Weather
- Visa
token_bound: false
token_urls:
- https://sorted.travel/oauth/token
---
