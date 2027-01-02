---
authorization_urls: []
description: ''
docs: https://roame.travel/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Roame Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Roame publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Roame API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Roame
provider_slug: roame
schemes: []
scope_count: 7
scope_names:
- docs:read
- usage:read
- search:cached
- search:live
- alerts:read
- alerts:write
- offline_access
scopes:
- description: Read guides and catalog (list_programs, search_locations, get_locations, search_docs, read_docs_page).
  flows: []
  scope: docs:read
- description: Read remaining credits, membership allowance, reset date and limits (get_my_usage).
  flows: []
  scope: usage:read
- description: Cached SkyView search (search_award_fares, search_availability).
  flows: []
  scope: search:cached
- description: Live award search (search_live_award_fares, poll_search_results).
  flows: []
  scope: search:live
- description: Read flight alerts and recent matches (list_flight_alerts, list_alert_matches).
  flows: []
  scope: alerts:read
- description: '"Alert write access lets it create, change, and delete your alerts." (create_flight_alert, update_flight_alert, delete_flight_alert)'
  flows: []
  scope: alerts:write
- description: '"Offline access lets it stay connected between visits." Listed in the authorization server scopes_supported.'
  flows: []
  scope: offline_access
slug: roame-scopes
source_filename: roame-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://routes.roame.travel/.well-known/oauth-protected-resource\n- https://clerk.roame.travel/.well-known/oauth-authorization-server\n- https://roame.travel/mcp\ndocs: https://roame.travel/mcp\nauthorization_server: https://clerk.roame.travel\nscopes:\n- name: docs:read\n  description: Read guides and catalog (list_programs, search_locations, get_locations, search_docs, read_docs_page).\n- name: usage:read\n  description: Read remaining credits, membership allowance, reset date and limits (get_my_usage).\n- name: search:cached\n  description: Cached SkyView search (search_award_fares, search_availability).\n- name: search:live\n  description: Live award search (search_live_award_fares, poll_search_results).\n- name: alerts:read\n  description: Read flight alerts and recent matches (list_flight_alerts, list_alert_matches).\n- name: alerts:write\n  description: '\"Alert write access lets it create, change, and delete your\
  \ alerts.\" (create_flight_alert, update_flight_alert, delete_flight_alert)'\n- name: offline_access\n  description: '\"Offline access lets it stay connected between visits.\" Listed in the authorization server scopes_supported.'\n"
source_yaml_url: https://artifacts.apis.io/roame/scopes/roame-scopes.yml
summary_line: 7 scopes
tags:
- Flights
- Hotels
- Points
- Miles
- Travel Search
- Membership
- Award Travel
token_bound: false
token_urls: []
---
