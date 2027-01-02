---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: koromo Scopes
name_suffix: OAuth Scopes
note: Scopes are the scopes_supported list of Terasu's OAuth protected-resource document (GET, HTTP 200) for its MCP endpoint https://terasu.koromo.io/api/mcp. No descriptions are published. The rondo, Workline, musubi, Nobori and Tally protected-resource documents publish no scopes_supported. rondo's AI page describes user-chosen grants (read-only vs create/change, per calendar) without naming scope strings.
oauth_evidence: true
overview: 'koromo publishes 21 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the koromo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: koromo
provider_slug: koromo-io
schemes: []
scope_count: 21
scope_names:
- rooms:read
- rooms:write
- rooms:delete
- members:read
- members:write
- files:read
- files:write
- pages:read
- pages:write
- messages:read
- messages:write
- tasks:read
- tasks:write
- stakeholders:read
- stakeholders:write
- workspace:read
- workspace:write
- agents:read
- agents:write
- pipeline:read
- signal:read
scopes:
- description: ''
  flows: []
  scope: rooms:read
- description: ''
  flows: []
  scope: rooms:write
- description: ''
  flows: []
  scope: rooms:delete
- description: ''
  flows: []
  scope: members:read
- description: ''
  flows: []
  scope: members:write
- description: ''
  flows: []
  scope: files:read
- description: ''
  flows: []
  scope: files:write
- description: ''
  flows: []
  scope: pages:read
- description: ''
  flows: []
  scope: pages:write
- description: ''
  flows: []
  scope: messages:read
- description: ''
  flows: []
  scope: messages:write
- description: ''
  flows: []
  scope: tasks:read
- description: ''
  flows: []
  scope: tasks:write
- description: ''
  flows: []
  scope: stakeholders:read
- description: ''
  flows: []
  scope: stakeholders:write
- description: ''
  flows: []
  scope: workspace:read
- description: ''
  flows: []
  scope: workspace:write
- description: ''
  flows: []
  scope: agents:read
- description: ''
  flows: []
  scope: agents:write
- description: ''
  flows: []
  scope: pipeline:read
- description: ''
  flows: []
  scope: signal:read
slug: koromo-io-scopes
source_filename: koromo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source: https://terasu.koromo.io/.well-known/oauth-protected-resource

  note: Scopes are the scopes_supported list of Terasu''s OAuth protected-resource document (GET, HTTP 200) for its MCP endpoint https://terasu.koromo.io/api/mcp. No descriptions are published. The rondo, Workline, musubi, Nobori and Tally protected-resource documents publish no scopes_supported. rondo''s AI page describes user-chosen grants (read-only vs create/change, per calendar) without naming scope strings.

  resource: https://terasu.koromo.io/api/mcp

  scopes:

  - {name: ''rooms:read''}

  - {name: ''rooms:write''}

  - {name: ''rooms:delete''}

  - {name: ''members:read''}

  - {name: ''members:write''}

  - {name: ''files:read''}

  - {name: ''files:write''}

  - {name: ''pages:read''}

  - {name: ''pages:write''}

  - {name: ''messages:read''}

  - {name: ''messages:write''}

  - {name: ''tasks:read''}

  - {name: ''tasks:write''}

  - {name: ''stakeholders:read''}

  - {name: ''stakeholders:write''}

  - {name: ''workspace:read''}

  - {name: ''workspace:write''}

  - {name: ''agents:read''}

  - {name: ''agents:write''}

  - {name: ''pipeline:read''}

  - {name: ''signal:read''}

  '
source_yaml_url: https://artifacts.apis.io/koromo-io/scopes/koromo-io-scopes.yml
summary_line: 21 scopes
tags:
- Company
- Artificial Intelligence
- Software Development
- Consulting
- CRM
- MCP
- Software-as-a-Service
- Japan
token_bound: false
token_urls: []
---
