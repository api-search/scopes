---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Throxy Scopes
name_suffix: OAuth Scopes
note: Scope names read from the protected-resource and authorization-server metadata documents; the provider publishes no scope descriptions.
oauth_evidence: true
overview: 'Throxy publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Throxy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Throxy
provider_slug: throxy
schemes: []
scope_count: 10
scope_names:
- organizations:read
- organizations:write
- bookings:read
- bookings:write
- booking_types:read
- booking_types:write
- availability:read
- hosts:read
- hosts:write
- offline_access
scopes:
- description: ''
  flows: []
  scope: organizations:read
- description: ''
  flows: []
  scope: organizations:write
- description: ''
  flows: []
  scope: bookings:read
- description: ''
  flows: []
  scope: bookings:write
- description: ''
  flows: []
  scope: booking_types:read
- description: ''
  flows: []
  scope: booking_types:write
- description: ''
  flows: []
  scope: availability:read
- description: ''
  flows: []
  scope: hosts:read
- description: ''
  flows: []
  scope: hosts:write
- description: ''
  flows: []
  scope: offline_access
slug: throxy-scopes
source_filename: throxy-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://calendar.throxy.com/.well-known/oauth-protected-resource\n- https://calendar.throxy.com/.well-known/oauth-authorization-server/api/auth\nname: Throxy Calendar OAuth scopes\nresource: https://calendar.throxy.com/api/mcp\nscopes:\n- name: organizations:read\n  source: scopes_supported\n- name: organizations:write\n  source: scopes_supported\n- name: bookings:read\n  source: scopes_supported\n- name: bookings:write\n  source: scopes_supported\n- name: booking_types:read\n  source: scopes_supported\n- name: booking_types:write\n  source: scopes_supported\n- name: availability:read\n  source: scopes_supported\n- name: hosts:read\n  source: scopes_supported\n- name: hosts:write\n  source: scopes_supported\n- name: offline_access\n  source: authorization server scopes_supported only\ndocs: null\nnote: Scope names read from the protected-resource and authorization-server metadata documents; the provider publishes no scope\
  \ descriptions.\n"
source_yaml_url: https://artifacts.apis.io/throxy/scopes/throxy-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Sales
- Outbound Sales
- Lead Generation
- Meeting Booking
- Calendar
- MCP
token_bound: false
token_urls: []
---
