---
api_specs:
- filename: stardrift-mcp-server-api-openapi.yml
  format: yaml
  label: Stardrift MCP Server API
  slug: stardrift-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stardrift/openapi/stardrift-mcp-server-api-openapi.yml
- filename: stardrift-saved-api-openapi.yml
  format: yaml
  label: Stardrift Saved API
  slug: stardrift-saved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stardrift/openapi/stardrift-saved-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.stardrift.ai/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Stardrift Scopes
name_suffix: OAuth Scopes
note: Scope table from the docs "What you are granting" section; offline_access appears in the protected-resource metadata scopes_supported. The authorization server also lists openid, profile, email, phone and full_access, which the docs do not describe.
oauth_evidence: true
overview: 'Stardrift publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Stardrift API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Stardrift
provider_slug: stardrift
schemes: []
scope_count: 7
scope_names:
- guides:read
- guides:write
- bookings:read
- saved:read
- saved:write
- offline_access
- saved:import
scopes:
- description: Read your trips and itineraries
  flows: []
  scope: guides:read
- description: Create trips; add, edit, move, and remove entries; record stays/events; change trip visibility
  flows: []
  scope: guides:write
- description: Read bookings and obtain your private booking-import address
  flows: []
  scope: bookings:read
- description: Read your lists and their contents; search place suggestions
  flows: []
  scope: saved:read
- description: Create and publish lists; edit captions/sections; add and remove saved places
  flows: []
  scope: saved:write
- description: Listed in scopes_supported of https://stardrift.ai/.well-known/oauth-protected-resource (refresh tokens); not described in docs.
  flows: []
  scope: offline_access
- description: 'Docs (Import Social Post): the route "takes only its saved:import token, which OAuth clients never hold."'
  flows: []
  scope: saved:import
slug: stardrift-scopes
source_filename: stardrift-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.stardrift.ai/\ndocs: https://docs.stardrift.ai/\nnote: Scope table from the docs \"What you are granting\" section; offline_access appears in the protected-resource metadata scopes_supported. The authorization server also lists openid, profile, email, phone and full_access, which the docs do not describe.\nscopes:\n- name: guides:read\n  description: Read your trips and itineraries\n- name: guides:write\n  description: Create trips; add, edit, move, and remove entries; record stays/events; change trip visibility\n- name: bookings:read\n  description: Read bookings and obtain your private booking-import address\n- name: saved:read\n  description: Read your lists and their contents; search place suggestions\n- name: saved:write\n  description: Create and publish lists; edit captions/sections; add and remove saved places\n- name: offline_access\n  description: Listed in scopes_supported of https://stardrift.ai/.well-known/oauth-protected-resource\
  \ (refresh tokens); not described in docs.\n- name: saved:import\n  description: 'Docs (Import Social Post): the route \"takes only its saved:import token, which OAuth clients never hold.\"'\n  public: false\n"
source_yaml_url: https://artifacts.apis.io/stardrift/scopes/stardrift-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Travel
- Trip Planning
- Artificial Intelligence
- Itineraries
- MCP
- Model Context Protocol
token_bound: false
token_urls: []
---
