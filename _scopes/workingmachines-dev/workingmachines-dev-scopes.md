---
api_specs:
- filename: workingmachines-dev-actions-api-openapi.yml
  format: yaml
  label: Working Machines Actions API
  slug: workingmachines-dev-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-actions-api-openapi.yml
- filename: workingmachines-dev-catalog-api-openapi.yml
  format: yaml
  label: Working Machines Catalog API
  slug: workingmachines-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-catalog-api-openapi.yml
- filename: workingmachines-dev-health-api-openapi.yml
  format: yaml
  label: Working Machines Health API
  slug: workingmachines-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-health-api-openapi.yml
- filename: workingmachines-dev-mcp-api-openapi.yml
  format: yaml
  label: Working Machines MCP API
  slug: workingmachines-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-mcp-api-openapi.yml
authorization_urls:
- https://app.workingmachines.dev/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Working Machines Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Working Machines publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Working Machines API on a user''s behalf.


  Tokens are issued from https://app.workingmachines.dev/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Working Machines
provider_slug: workingmachines-dev
schemes:
- description: OAuth 2.1 authorization for user-controlled MCP clients.
  flows:
  - authorizationUrl: https://app.workingmachines.dev/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://app.workingmachines.dev/auth/oauth2/token
  name: oauth2
  source: openapi/workingmachines-dev-openapi.json
scope_count: 4
scope_names:
- mcp:tools
- offline_access
- openid
- profile
scopes:
- description: Discover and invoke tools authorized for the workspace.
  flows:
  - authorizationCode
  scope: mcp:tools
- description: Refresh access without repeating consent every session.
  flows:
  - authorizationCode
  scope: offline_access
- description: Confirm the user's identity.
  flows:
  - authorizationCode
  scope: openid
- description: Read the user's basic profile.
  flows:
  - authorizationCode
  scope: profile
slug: workingmachines-dev-scopes
source_filename: workingmachines-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/workingmachines-dev-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/workingmachines-dev-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.workingmachines.dev/auth/oauth2/authorize\n    tokenUrl: https://app.workingmachines.dev/auth/oauth2/token\n  description: OAuth 2.1 authorization for user-controlled MCP clients.\nscopes:\n- scope: mcp:tools\n  description: Discover and invoke tools authorized for the workspace.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/workingmachines-dev-openapi.json\n- scope: offline_access\n  description: Refresh access without repeating consent every session.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/workingmachines-dev-openapi.json\n- scope: openid\n  description: Confirm the user's identity.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/workingmachines-dev-openapi.json\n- scope: profile\n  description:\
  \ Read the user's basic profile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/workingmachines-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/workingmachines-dev/scopes/workingmachines-dev-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Artificial Intelligence
- Integration
- Platform
- Agents
- Automation
- Company
token_bound: false
token_urls:
- https://app.workingmachines.dev/auth/oauth2/token
---
