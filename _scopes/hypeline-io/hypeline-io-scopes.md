---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hypeline Scopes
name_suffix: OAuth Scopes
note: These are permission scopes attached to hype_ API keys, not OAuth 2.0 scopes; no OAuth flow is documented. Each is quoted from the operation descriptions in the generated TypeScript SDK (src/generated/apis/*.ts). Scopes for sources, mutes and templates are not named there.
oauth_evidence: true
overview: 'Hypeline publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hypeline API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hypeline
provider_slug: hypeline-io
schemes: []
scope_count: 7
scope_names:
- alerts:read
- alerts:write
- destinations:read
- destinations:write
- history:read
- history:export
- render:write
scopes:
- description: Read alerts.
  flows: []
  scope: alerts:read
- description: Create, update and delete alerts ("Deletes an alert. Requires the alerts:write scope.").
  flows: []
  scope: alerts:write
- description: List destinations and an alert's destinations.
  flows: []
  scope: destinations:read
- description: Create, update, test, rotate the secret of and delete destinations ("Deletes a destination. Requires the destinations:write scope.").
  flows: []
  scope: destinations:write
- description: Query change history (/v1/events).
  flows: []
  scope: history:read
- description: Bulk export of events ("Requires the history:export scope (Team+).").
  flows: []
  scope: history:export
- description: Render endpoints (visual element picker / render).
  flows: []
  scope: render:write
slug: hypeline-io-scopes
source_filename: hypeline-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Hypeline API key scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://registry.npmjs.org/@hypeline-io/sdk/-/sdk-0.4.0.tgz\nkind: api-key-permissions\nnote: These are permission scopes attached to hype_ API keys, not OAuth 2.0 scopes; no OAuth flow is documented. Each is quoted from the operation descriptions in the generated TypeScript SDK (src/generated/apis/*.ts). Scopes for sources, mutes and templates are not named there.\nscopes:\n- name: alerts:read\n  description: Read alerts.\n- name: alerts:write\n  description: 'Create, update and delete alerts (\"Deletes an alert. Requires the alerts:write scope.\").'\n  operations: [createAlert, updateAlert, deleteAlert]\n- name: destinations:read\n  description: List destinations and an alert's destinations.\n- name: destinations:write\n  description: 'Create, update, test, rotate the secret of and delete destinations (\"Deletes a destination. Requires the destinations:write scope.\").'\n  operations: [createDestination,\
  \ updateDestination, deleteDestination, testDestination, rotateDestinationSecret]\n- name: history:read\n  description: Query change history (/v1/events).\n- name: history:export\n  description: 'Bulk export of events (\"Requires the history:export scope (Team+).\").'\n  operations: [exportEvents]\n  plan: Team+\n- name: render:write\n  description: Render endpoints (visual element picker / render).\n"
source_yaml_url: https://artifacts.apis.io/hypeline-io/scopes/hypeline-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- MCP
- AI Agents
- Web Monitoring
- Change Detection
- Feeds
- Events
token_bound: false
token_urls: []
---
