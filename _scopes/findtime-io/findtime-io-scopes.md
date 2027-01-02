---
api_specs:
- filename: findtime-io-time-intelligence-api-openapi-generated.yml
  format: yaml
  label: findtime.io Time Intelligence API
  slug: time-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findtime-io/openapi/_ae-authored/findtime-io-time-intelligence-api-openapi-generated.yml
- filename: findtime-io-booking-api-openapi-generated.yml
  format: yaml
  label: findtime.io Booking API
  slug: booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findtime-io/openapi/_ae-authored/findtime-io-booking-api-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://findtime.io/developers/mcp/#remote
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: findtime.io Scopes
name_suffix: OAuth Scopes
note: scopes_supported in the served OAuth metadata lists only time:read and meetings:plan; the booking scopes are documented and requested by name by custom clients. An API-key bearer is granted time:read and meetings:plan.
oauth_evidence: true
overview: 'findtime.io publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the findtime.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: findtime.io
provider_slug: findtime-io
schemes: []
scope_count: 4
scope_names:
- time:read
- meetings:plan
- booking:request
- booking:host
scopes:
- description: Covers time, timezone, DST, conversion, location and help tools; also check_proposed_time, get_team, list_teams and the read-only booking guest tools.
  flows: []
  scope: time:read
- description: Covers find_meeting_time and the saved-team writes (save_team, rename_team, delete_team).
  flows: []
  scope: meetings:plan
- description: 'For a guest''s agent: request_booking and reschedule_booking.'
  flows: []
  scope: booking:request
- description: 'For a host''s agent: the host booking tools; asking for it shows a findtime consent screen before Google sign-in.'
  flows: []
  scope: booking:host
slug: findtime-io-scopes
source_filename: findtime-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: findtime.io OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://findtime.io/developers/mcp/#remote; https://mcp.findtime.io/.well-known/oauth-protected-resource\ndocs: https://findtime.io/developers/mcp/#remote\nscopes:\n- scope: time:read\n  description: Covers time, timezone, DST, conversion, location and help tools; also check_proposed_time, get_team, list_teams and the read-only\n    booking guest tools.\n  advertised_in_metadata: true\n- scope: meetings:plan\n  description: Covers find_meeting_time and the saved-team writes (save_team, rename_team, delete_team).\n  advertised_in_metadata: true\n- scope: booking:request\n  description: 'For a guest''s agent: request_booking and reschedule_booking.'\n  advertised_in_metadata: false\n- scope: booking:host\n  description: 'For a host''s agent: the host booking tools; asking for it shows a findtime consent screen before Google sign-in.'\n  advertised_in_metadata: false\nnote: scopes_supported in the\
  \ served OAuth metadata lists only time:read and meetings:plan; the booking scopes are documented and requested by\n  name by custom clients. An API-key bearer is granted time:read and meetings:plan.\n"
source_yaml_url: https://artifacts.apis.io/findtime-io/scopes/findtime-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Timezone
- Scheduling
- Meeting Planning
- Calendar
- MCP
- Booking
- Date & Time
token_bound: false
token_urls: []
---
