---
api_specs:
- filename: dramacanva-com-openapi.yml
  format: yaml
  label: DramaCanvas REST API
  slug: dramacanvas-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dramacanva-com/openapi/dramacanva-com-openapi.yml
authorization_urls: []
description: ''
docs: https://dramacanva.com/docs/api/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: DramaCanvas Scopes
name_suffix: OAuth Scopes
note: scopes_supported from the authorization server metadata; REST Access keys carry the same scope names (GET /account account:read, GET /models models:read, submit/cancel tasks:write, read generation tasks:read).
oauth_evidence: true
overview: 'DramaCanvas publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the DramaCanvas API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DramaCanvas
provider_slug: dramacanva-com
schemes: []
scope_count: 12
scope_names:
- account:read
- models:read
- tasks:read
- tasks:write
- projects:read
- projects:write
- canvas:read
- canvas:write
- assets:read
- assets:write
- agent:run
- offline_access
scopes:
- description: ''
  flows: []
  scope: account:read
- description: ''
  flows: []
  scope: models:read
- description: ''
  flows: []
  scope: tasks:read
- description: ''
  flows: []
  scope: tasks:write
- description: ''
  flows: []
  scope: projects:read
- description: ''
  flows: []
  scope: projects:write
- description: ''
  flows: []
  scope: canvas:read
- description: ''
  flows: []
  scope: canvas:write
- description: ''
  flows: []
  scope: assets:read
- description: ''
  flows: []
  scope: assets:write
- description: ''
  flows: []
  scope: agent:run
- description: ''
  flows: []
  scope: offline_access
slug: dramacanva-com-scopes
source_filename: dramacanva-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: DramaCanvas OAuth scopes

  generated: ''2026-12-17''

  method: searched

  source: https://dramacanva.com/.well-known/oauth-authorization-server

  docs: https://dramacanva.com/docs/api/authentication

  note: scopes_supported from the authorization server metadata; REST Access keys carry the same scope names (GET /account account:read, GET /models models:read, submit/cancel tasks:write, read generation tasks:read).

  scopes:

  - {name: ''account:read'', operations: [get_account]}

  - {name: ''models:read'', operations: [list_models]}

  - {name: ''tasks:read'', operations: [get_generation]}

  - {name: ''tasks:write'', operations: [generate_media, cancel_generation]}

  - {name: ''projects:read''}

  - {name: ''projects:write''}

  - {name: ''canvas:read''}

  - {name: ''canvas:write''}

  - {name: ''assets:read''}

  - {name: ''assets:write''}

  - {name: ''agent:run''}

  - {name: offline_access}

  '
source_yaml_url: https://artifacts.apis.io/dramacanva-com/scopes/dramacanva-com-scopes.yml
summary_line: 12 scopes
tags:
- Company
- AI Video Generation
- Filmmaking
- Generative AI
- MCP
- Storyboards
- Creative Tools
token_bound: false
token_urls: []
---
