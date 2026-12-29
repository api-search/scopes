---
api_specs:
- filename: quantumdev-io-events-api-openapi.yml
  format: yaml
  label: QDEV Events API
  slug: quantumdev-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-events-api-openapi.yml
- filename: quantumdev-io-members-api-openapi.yml
  format: yaml
  label: QDEV Members API
  slug: quantumdev-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-members-api-openapi.yml
- filename: quantumdev-io-quantum-computers-api-openapi.yml
  format: yaml
  label: QDEV Quantum computers API
  slug: quantumdev-io-quantum-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-quantum-computers-api-openapi.yml
authorization_urls: []
description: ''
docs: https://quantumdev.io/docs/connector/sign-in/#the-rights
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: QDEV Scopes
name_suffix: OAuth Scopes
note: Scopes ("rights") apply to the MCP connector's member tools only; the public data REST API has no auth. Full scope names are the connector address plus the right. Apps ask for all five at sign-in.
oauth_evidence: true
overview: 'QDEV publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the QDEV API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: QDEV
provider_slug: quantumdev-io
schemes: []
scope_count: 5
scope_names:
- https://quantumdev.io/mcp/events.read
- https://quantumdev.io/mcp/events.write
- https://quantumdev.io/mcp/submissions.write
- https://quantumdev.io/mcp/profile.read
- https://quantumdev.io/mcp/profile.write
scopes:
- description: Read the member's saved events and event email settings.
  flows: []
  scope: https://quantumdev.io/mcp/events.read
- description: Save/remove events and change event emails and the member's calendar.
  flows: []
  scope: https://quantumdev.io/mcp/events.write
- description: Send events, corrections and links, manage submissions and listing claims.
  flows: []
  scope: https://quantumdev.io/mcp/submissions.write
- description: Read the member's profile, connected apps, progress and data export.
  flows: []
  scope: https://quantumdev.io/mcp/profile.read
- description: Change the member's profile, visibility, picture and sessions.
  flows: []
  scope: https://quantumdev.io/mcp/profile.write
slug: quantumdev-io-scopes
source_filename: quantumdev-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://quantumdev.io/docs/connector/sign-in/index.md\ndocs: https://quantumdev.io/docs/connector/sign-in/#the-rights\nname: QDEV connector OAuth scopes\nnote: Scopes (\"rights\") apply to the MCP connector's member tools only; the public data REST API has no auth. Full scope names are the connector address plus the right. Apps ask for all five at sign-in.\nscopes:\n- name: https://quantumdev.io/mcp/events.read\n  short: events.read\n  description: Read the member's saved events and event email settings.\n  tools: [list_my_events, get_my_event_emails]\n- name: https://quantumdev.io/mcp/events.write\n  short: events.write\n  description: Save/remove events and change event emails and the member's calendar.\n  tools: [save_event, remove_my_event, set_my_event_emails, end_my_calendar]\n- name: https://quantumdev.io/mcp/submissions.write\n  short: submissions.write\n  description: Send events, corrections and links, manage submissions\
  \ and listing claims.\n  tools: [submit_event, submit_correction, list_my_submissions, withdraw_submission, submit_link, mark_decisions_seen, claim_listing, confirm_listing_code]\n- name: https://quantumdev.io/mcp/profile.read\n  short: profile.read\n  description: Read the member's profile, connected apps, progress and data export.\n  tools: [list_events_for_me, get_my_profile, list_my_apps, get_my_progress, export_my_data]\n- name: https://quantumdev.io/mcp/profile.write\n  short: profile.write\n  description: Change the member's profile, visibility, picture and sessions.\n  tools: [update_my_profile, put_goal_away, put_back_profile_change, set_profile_art, sign_out_everywhere, set_what_others_see, set_profile_public, remove_my_picture, disconnect_this_app]\n"
source_yaml_url: https://artifacts.apis.io/quantumdev-io/scopes/quantumdev-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Quantum Computing
- Developer Education
- Events
- MCP
- Model Context Protocol
- QPU Directory
token_bound: false
token_urls: []
---
