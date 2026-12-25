---
api_specs:
- filename: eventsiq-io-openapi-generated.yml
  format: yaml
  label: EventsIQ Lead Intake and Postback API
  slug: inbound-webhook
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventsiq-io/openapi/_ae-authored/eventsiq-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.eventsiq.io/docs/ai-assistants
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: EventsIQ Scopes
name_suffix: OAuth Scopes
note: Not OAuth scope strings. These are the two permission levels a person picks when making an MCP key or allowing an MCP sign-in. The docs publish no scope identifiers.
oauth_evidence: true
overview: 'EventsIQ publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EventsIQ API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EventsIQ
provider_slug: eventsiq-io
schemes: []
scope_count: 2
scope_names:
- Read only
- Read and write
scopes:
- description: reports, leads, destinations, routing and campaigns. It changes nothing.
  flows: []
  scope: Read only
- description: everything Read only can do, plus creating and editing; every change is previewed first. Cannot delete anything, change settings, connect ad accounts or manage API keys.
  flows: []
  scope: Read and write
slug: eventsiq-io-scopes
source_filename: eventsiq-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: EventsIQ scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.eventsiq.io/docs/ai-assistants.md\ndocs: https://www.eventsiq.io/docs/ai-assistants\nnote: Not OAuth scope strings. These are the two permission levels a person picks when making an MCP key or allowing an MCP sign-in. The docs publish no scope identifiers.\nscopes:\n- name: Read only\n  description: \"reports, leads, destinations, routing and campaigns. It changes nothing.\"\n  who_can_grant: Anyone signed in can make a Read only key.\n- name: Read and write\n  description: everything Read only can do, plus creating and editing; every change is previewed first. Cannot delete anything, change settings, connect ad accounts or manage API keys.\n  who_can_grant: A Read and write key needs the account owner (or a role permitted by the owner, per the docs page).\n"
source_yaml_url: https://artifacts.apis.io/eventsiq-io/scopes/eventsiq-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Lead Distribution
- Lead Generation
- Ad Tracking
- Conversion API
- Marketing
- Webhooks
- MCP
token_bound: false
token_urls: []
---
