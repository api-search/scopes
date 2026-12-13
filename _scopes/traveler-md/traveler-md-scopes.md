---
api_specs:
- filename: traveler-md-discovery-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. Discovery API
  slug: traveler-md-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-discovery-api-openapi.yml
- filename: traveler-md-mcp-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. MCP API
  slug: traveler-md-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-mcp-api-openapi.yml
- filename: traveler-md-oauth-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. OAuth API
  slug: traveler-md-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-oauth-api-openapi.yml
authorization_urls:
- https://connect.traveler.md/v1/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: TravelAI Solutions Inc. Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'TravelAI Solutions Inc. publishes 7 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the TravelAI Solutions Inc. API on a user''s behalf.


  Tokens are issued from https://connect.traveler.md/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TravelAI Solutions Inc.
provider_slug: traveler-md
schemes:
- description: 'OAuth 2.1 authorization code flow with PKCE (S256) and open dynamic client registration. Request the narrowest set of scopes the task needs: the traveler sees and approves each one on the consent screen, and can revoke any of them later without losing the underlying files.'
  flows:
  - authorizationUrl: https://connect.traveler.md/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://connect.traveler.md/v1/oauth/token
  name: travelerOAuth
  source: openapi/traveler-md-openapi.json
scope_count: 7
scope_names:
- profile.create
- profile.read
- profile.update
- trip.create
- trip.list
- trip.read
- trip.update
scopes:
- description: Start the traveler's traveler.md profile when they do not have one yet.
  flows:
  - authorizationCode
  scope: profile.create
- description: 'Read the traveler''s traveler.md profile: how they travel, what they prefer, and what they will not accept.'
  flows:
  - authorizationCode
  scope: profile.read
- description: Write approved preference updates back to the profile, so what is learned here reaches the traveler's next assistant.
  flows:
  - authorizationCode
  scope: profile.update
- description: Open a new trip.md, including for an idea the traveler is only dreaming about.
  flows:
  - authorizationCode
  scope: trip.create
- description: List the traveler's trips, dreamed of, planned, booked, in progress, or past.
  flows:
  - authorizationCode
  scope: trip.list
- description: 'Read one trip.md in full: dates, status, bookings, and everything recorded about that journey.'
  flows:
  - authorizationCode
  scope: trip.read
- description: Update an existing trip.md as plans firm up, or archive it out of the active list.
  flows:
  - authorizationCode
  scope: trip.update
slug: traveler-md-scopes
source_filename: traveler-md-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/traveler-md-openapi.json\nschemes:\n- name: travelerOAuth\n  source: openapi/traveler-md-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://connect.traveler.md/v1/oauth/authorize\n    tokenUrl: https://connect.traveler.md/v1/oauth/token\n  description: 'OAuth 2.1 authorization code flow with PKCE (S256) and open dynamic client registration.\n    Request the narrowest set of scopes the task needs: the traveler sees and approves each\n    one on the consent screen, and can revoke any of them later without losing the underlying\n    files.'\nscopes:\n- scope: profile.create\n  description: Start the traveler's traveler.md profile when they do not have one yet.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traveler-md-openapi.json\n- scope: profile.read\n  description: 'Read the traveler''s traveler.md profile: how they travel, what they prefer,\n    and what they will not accept.'\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/traveler-md-openapi.json\n- scope: profile.update\n  description: Write approved preference updates back to the profile, so what is learned here\n    reaches the traveler's next assistant.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traveler-md-openapi.json\n- scope: trip.create\n  description: Open a new trip.md, including for an idea the traveler is only dreaming about.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traveler-md-openapi.json\n- scope: trip.list\n  description: List the traveler's trips, dreamed of, planned, booked, in progress, or past.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traveler-md-openapi.json\n- scope: trip.read\n  description: 'Read one trip.md in full: dates, status, bookings, and everything recorded about\n    that journey.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traveler-md-openapi.json\n- scope: trip.update\n  description: Update an existing\
  \ trip.md as plans firm up, or archive it out of the active\n    list.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traveler-md-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/traveler-md/scopes/traveler-md-scopes.yml
summary_line: 7 scopes · authorizationCode
tags:
- Travel
- Artificial Intelligence
- Memory
- Platform
token_bound: false
token_urls:
- https://connect.traveler.md/v1/oauth/token
---
