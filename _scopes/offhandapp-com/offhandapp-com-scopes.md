---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Offhand Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Offhand publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Offhand API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Offhand
provider_slug: offhandapp-com
schemes: []
scope_count: 2
scope_names:
- offhand:read
- offhand:report
scopes:
- description: Read the shared list (advertised in scopes_supported).
  flows: []
  scope: offhand:read
- description: Report on tasks (advertised in scopes_supported).
  flows: []
  scope: offhand:report
slug: offhandapp-com-scopes
source_filename: offhandapp-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: Offhand OAuth scopes

  generated: ''2026-12-19''

  method: probed

  source: https://offhandapp.com/.well-known/oauth-protected-resource/mcp

  scopes:

  - {name: ''offhand:read'', description: ''Read the shared list (advertised in scopes_supported).''}

  - {name: ''offhand:report'', description: ''Report on tasks (advertised in scopes_supported).''}

  '
source_yaml_url: https://artifacts.apis.io/offhandapp-com/scopes/offhandapp-com-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- Collaboration
- Task Management
- MCP
- AI Agents
token_bound: false
token_urls: []
---
