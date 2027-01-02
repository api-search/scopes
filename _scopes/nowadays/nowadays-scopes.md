---
api_specs:
- filename: nowadays-admin-api-openapi.yml
  format: yaml
  label: Nowadays Admin API
  slug: nowadays-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowadays/openapi/nowadays-admin-api-openapi.yml
- filename: nowadays-events-api-openapi.yml
  format: yaml
  label: Nowadays Events API
  slug: nowadays-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowadays/openapi/nowadays-events-api-openapi.yml
authorization_urls: []
description: 'The Nowadays REST API uses a two-scope model on its issued API keys. A key

  without the scope an endpoint needs returns `403 Forbidden`. Scopes are

  attached at issuance by the Nowadays team — not self-service — so a client

  cannot escalate itself after the key is minted.

  '
docs: https://docs.nowadays.ai/api/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Nowadays Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Nowadays publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nowadays API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nowadays
provider_slug: nowadays
schemes: []
scope_count: 2
scope_names:
- events
- audit_events
scopes:
- description: Every `/v1/events` endpoint — list, get, create and update events in the key owner's reachable set within their organization.
  flows: []
  scope: events
- description: Read the organization's audit feed at `GET /v1/admin/audit`. An audit key belongs to the organization (not to one person), reads the feed and nothing else, and cannot read or change events. Conversely, an `events` key cannot read the audit feed.
  flows: []
  scope: audit_events
slug: nowadays-scopes
source_filename: nowadays-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.nowadays.ai/api/authentication.md\ndocs: https://docs.nowadays.ai/api/authentication\nname: Nowadays API key scopes\ndescription: |\n  The Nowadays REST API uses a two-scope model on its issued API keys. A key\n  without the scope an endpoint needs returns `403 Forbidden`. Scopes are\n  attached at issuance by the Nowadays team — not self-service — so a client\n  cannot escalate itself after the key is minted.\nscopes:\n  - name: events\n    description: Every `/v1/events` endpoint — list, get, create and update\n      events in the key owner's reachable set within their organization.\n    endpoints:\n      - GET /v1/events\n      - GET /v1/events/{id}\n      - POST /v1/events\n      - PATCH /v1/events/{id}\n  - name: audit_events\n    description: Read the organization's audit feed at `GET /v1/admin/audit`.\n      An audit key belongs to the organization (not to one person), reads the\n      feed and nothing else,\
  \ and cannot read or change events. Conversely, an\n      `events` key cannot read the audit feed.\n    endpoints:\n      - GET /v1/admin/audit\nnotes:\n  - Scopes are additive on a single key, but in practice the audit feed is\n    issued as its own key because it is organization-bound rather than\n    person-bound.\n  - The MCP server at /mcp does not use these REST scopes — it authorises\n    through OAuth 2.1 and tools act as the signed-in user.\n"
source_yaml_url: https://artifacts.apis.io/nowadays/scopes/nowadays-scopes.yml
summary_line: 2 scopes
tags:
- Artificial Intelligence
- Event Planning
- Corporate Events
- Venue Sourcing
- Hospitality
- RFP
- Event
- Meetings
- MCP
token_bound: false
token_urls: []
---
