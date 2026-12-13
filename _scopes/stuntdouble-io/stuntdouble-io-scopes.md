---
api_specs:
- filename: stuntdouble-io-a2a-api-openapi.yml
  format: yaml
  label: Stunt Double A2a API
  slug: stuntdouble-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-a2a-api-openapi.yml
- filename: stuntdouble-io-auth-api-openapi.yml
  format: yaml
  label: Stunt Double Auth API
  slug: stuntdouble-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-auth-api-openapi.yml
- filename: stuntdouble-io-desktop-api-openapi.yml
  format: yaml
  label: Stunt Double Desktop API
  slug: stuntdouble-io-desktop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-desktop-api-openapi.yml
- filename: stuntdouble-io-discovery-api-openapi.yml
  format: yaml
  label: Stunt Double Discovery API
  slug: stuntdouble-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-discovery-api-openapi.yml
- filename: stuntdouble-io-mcp-api-openapi.yml
  format: yaml
  label: Stunt Double MCP API
  slug: stuntdouble-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-mcp-api-openapi.yml
- filename: stuntdouble-io-status-api-openapi.yml
  format: yaml
  label: Stunt Double Status API
  slug: stuntdouble-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-status-api-openapi.yml
authorization_urls:
- https://app.stuntdouble.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Stunt Double Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Stunt Double publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Stunt Double API on a user''s behalf.


  Tokens are issued from https://app.stuntdouble.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Stunt Double
provider_slug: stuntdouble-io
schemes:
- description: OAuth 2.1 with PKCE and dynamic client registration. MCP clients discover these endpoints automatically from https://app.stuntdouble.io/.well-known/oauth-authorization-server. Request only the scopes the client needs; a client that requests none is granted all of them.
  flows:
  - authorizationUrl: https://app.stuntdouble.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.stuntdouble.io/oauth/token
  name: oauth2
  source: openapi/stuntdouble-io-openapi.json
scope_count: 3
scope_names:
- mcp:read
- mcp:run
- mcp:write
scopes:
- description: 'Read workspaces and their contents: members, projects, actors, checklists, interviews, workflows, feedback, run results and Stunt Double Index reports.'
  flows:
  - authorizationCode
  scope: mcp:read
- description: Start checklist runs, workflow runs, interviews and Stunt Double Index re-runs for domains you own. Checklist, workflow and interview runs consume the workspace run allowance.
  flows:
  - authorizationCode
  scope: mcp:run
- description: Create and edit projects, actors, actor knowledge, guidelines, checklists, interviews, workflows and feedback statuses.
  flows:
  - authorizationCode
  scope: mcp:write
slug: stuntdouble-io-scopes
source_filename: stuntdouble-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/stuntdouble-io-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/stuntdouble-io-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.stuntdouble.io/oauth/authorize\n    tokenUrl: https://app.stuntdouble.io/oauth/token\n  description: OAuth 2.1 with PKCE and dynamic client registration. MCP clients discover these\n    endpoints automatically from https://app.stuntdouble.io/.well-known/oauth-authorization-server.\n    Request only the scopes the client needs; a client that requests none is granted all of\n    them.\nscopes:\n- scope: mcp:read\n  description: 'Read workspaces and their contents: members, projects, actors, checklists, interviews,\n    workflows, feedback, run results and Stunt Double Index reports.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/stuntdouble-io-openapi.json\n- scope: mcp:run\n  description: Start checklist runs, workflow runs, interviews\
  \ and Stunt Double Index re-runs\n    for domains you own. Checklist, workflow and interview runs consume the workspace run allowance.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/stuntdouble-io-openapi.json\n- scope: mcp:write\n  description: Create and edit projects, actors, actor knowledge, guidelines, checklists, interviews,\n    workflows and feedback statuses.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/stuntdouble-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stuntdouble-io/scopes/stuntdouble-io-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Product Testing
- User Research
- AI Actors
- Design Tools
- Integration
token_bound: false
token_urls:
- https://app.stuntdouble.io/oauth/token
---
