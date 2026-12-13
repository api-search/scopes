---
api_specs:
- filename: linear-app-openapi-generated.yml
  format: yaml
  label: Linear API
  slug: linear-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linear-app/openapi/_ae-authored/linear-app-openapi-generated.yml
authorization_urls:
- https://linear.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Linear Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Linear publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Linear API on a user''s behalf.


  Tokens are issued from https://api.linear.app/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Linear
provider_slug: linear-app
schemes:
- description: OAuth 2.0 authorization code flow
  flows:
  - authorizationUrl: https://linear.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.linear.app/oauth/token
  name: OAuth2
  source: openapi/linear-graphql-openapi.yml
scope_count: 4
scope_names:
- issues:create
- issues:read
- read
- write
scopes:
- description: Create issues
  flows:
  - authorizationCode
  scope: issues:create
- description: Read issues
  flows:
  - authorizationCode
  scope: issues:read
- description: Read access to all resources
  flows:
  - authorizationCode
  scope: read
- description: Write access to all resources
  flows:
  - authorizationCode
  scope: write
slug: linear-app-scopes
source_filename: linear-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/linear-graphql-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/linear-graphql-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://linear.app/oauth/authorize\n    tokenUrl: https://api.linear.app/oauth/token\n  description: OAuth 2.0 authorization code flow\nscopes:\n- scope: issues:create\n  description: Create issues\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/linear-graphql-openapi.yml\n- scope: issues:read\n  description: Read issues\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/linear-graphql-openapi.yml\n- scope: read\n  description: Read access to all resources\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/linear-graphql-openapi.yml\n- scope: write\n  description: Write access to all resources\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/linear-graphql-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/linear-app/scopes/linear-app-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Project Management
- Issue Tracking
- Productivity
- Software-as-a-Service
- GraphQL
- Developer Tools
- Agents
token_bound: false
token_urls:
- https://api.linear.app/oauth/token
---
