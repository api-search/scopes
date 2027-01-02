---
api_specs:
- filename: railway-app-asyncapi.yml
  format: yaml
  label: Railway Logs API
  slug: railway-app-logs-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/railway-app/asyncapi/railway-app-asyncapi.yml
- filename: railway-app-oauth-api-openapi.yml
  format: yaml
  label: Railway OAuth API
  slug: railway-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/railway-app/openapi/railway-app-oauth-api-openapi.yml
- filename: railway-app-graph-ql-api-openapi.yml
  format: yaml
  label: Railway Graph QL API
  slug: railway-app-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/railway-app/openapi/railway-app-graph-ql-api-openapi.yml
authorization_urls:
- https://backboard.railway.com/oauth/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Railway Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Railway publishes 12 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Railway API on a user''s behalf.


  Tokens are issued from https://backboard.railway.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Railway
provider_slug: railway-app
schemes:
- description: Login with Railway (OAuth 2.0 + OIDC, PKCE S256). The authoritative scope list is `scopes_supported` in the OIDC discovery document.
  flows:
  - authorizationUrl: https://backboard.railway.com/oauth/auth
    flow: authorizationCode
    tokenUrl: https://backboard.railway.com/oauth/token
  name: oauth2
  source: openapi/railway-app-openapi.json
scope_count: 12
scope_names:
- email
- notifications
- offline_access
- openid
- profile
- project:admin
- project:member
- project:viewer
- ssh_keys
- workspace:admin
- workspace:member
- workspace:viewer
scopes:
- description: Read the user's email address
  flows:
  - authorizationCode
  scope: email
- description: Read and manage notifications
  flows:
  - authorizationCode
  scope: notifications
- description: Receive a refresh token (request with prompt=consent)
  flows:
  - authorizationCode
  scope: offline_access
- description: OpenID Connect sign-in
  flows:
  - authorizationCode
  scope: openid
- description: Read the user's basic profile
  flows:
  - authorizationCode
  scope: profile
- description: Full administrative access to selected projects
  flows:
  - authorizationCode
  scope: project:admin
- description: Read and write selected projects
  flows:
  - authorizationCode
  scope: project:member
- description: Read-only access to selected projects
  flows:
  - authorizationCode
  scope: project:viewer
- description: Manage the user's SSH keys
  flows:
  - authorizationCode
  scope: ssh_keys
- description: Full administrative access to selected workspaces
  flows:
  - authorizationCode
  scope: workspace:admin
- description: Read and write selected workspaces
  flows:
  - authorizationCode
  scope: workspace:member
- description: Read-only access to selected workspaces
  flows:
  - authorizationCode
  scope: workspace:viewer
slug: railway-app-scopes
source_filename: railway-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: derived\nsource: openapi/railway-app-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/railway-app-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://backboard.railway.com/oauth/auth\n    tokenUrl: https://backboard.railway.com/oauth/token\n  description: Login with Railway (OAuth 2.0 + OIDC, PKCE S256). The authoritative scope list\n    is `scopes_supported` in the OIDC discovery document.\nscopes:\n- scope: email\n  description: Read the user's email address\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: notifications\n  description: Read and manage notifications\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: offline_access\n  description: Receive a refresh token (request with prompt=consent)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: openid\n  description: OpenID\
  \ Connect sign-in\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: profile\n  description: Read the user's basic profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: project:admin\n  description: Full administrative access to selected projects\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: project:member\n  description: Read and write selected projects\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: project:viewer\n  description: Read-only access to selected projects\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: ssh_keys\n  description: Manage the user's SSH keys\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: workspace:admin\n  description: Full administrative access to selected workspaces\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/railway-app-openapi.json\n- scope: workspace:member\n  description: Read and write selected workspaces\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n- scope: workspace:viewer\n  description: Read-only access to selected workspaces\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/railway-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/railway-app/scopes/railway-app-scopes.yml
summary_line: 12 scopes · authorizationCode
tags:
- Deployment
- Platform-as-a-Service
- Cloud
- Infrastructure
- GraphQL
- DevOps
- Real-Time
token_bound: false
token_urls:
- https://backboard.railway.com/oauth/token
---
