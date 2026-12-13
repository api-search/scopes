---
api_specs:
- filename: routebase-api-specs-api-openapi.yml
  format: yaml
  label: Routebase API Specs API
  slug: routebase-api-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routebase/openapi/routebase-api-specs-api-openapi.yml
- filename: routebase-ci-test-runs-api-openapi.yml
  format: yaml
  label: Routebase CI & Test Runs API
  slug: routebase-ci-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routebase/openapi/routebase-ci-test-runs-api-openapi.yml
- filename: routebase-docs-as-code-api-openapi.yml
  format: yaml
  label: Routebase Docs as Code API
  slug: routebase-docs-as-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routebase/openapi/routebase-docs-as-code-api-openapi.yml
- filename: routebase-scim-api-openapi.yml
  format: yaml
  label: Routebase SCIM API
  slug: routebase-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routebase/openapi/routebase-scim-api-openapi.yml
- filename: routebase-security-api-openapi.yml
  format: yaml
  label: Routebase Security API
  slug: routebase-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routebase/openapi/routebase-security-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.routebase.dev/api-keys/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Routebase Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Routebase publishes 42 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Routebase API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Routebase
provider_slug: routebase
schemes: []
scope_count: 42
scope_names:
- projects:read
- projects:write
- projects:delete
- projects:manage-members
- specs:read
- specs:write
- specs:publish
- specs:delete
- specs:branch
- specs:merge
- specs:review
- tests:read
- tests:write
- tests:execute
- security:read
- security:write
- security:execute
- mock-server:read
- mock-server:manage
- monitoring:read
- monitoring:write
- gateway:read
- gateway:write
- gateway:deploy
- catalog:read
- catalog:write
- docs:read
- docs:write
- docs:publish
- docs:manage-portal
- notifications:read
- notifications:manage
- ai:use
- ai:manage
- billing:read
- billing:manage
- org:manage-members
- org:manage-teams
- org:manage-settings
- org:manage-security
- org:manage-governance
- org:delete
scopes:
- description: ''
  flows: []
  scope: projects:read
- description: ''
  flows: []
  scope: projects:write
- description: ''
  flows: []
  scope: projects:delete
- description: ''
  flows: []
  scope: projects:manage-members
- description: ''
  flows: []
  scope: specs:read
- description: ''
  flows: []
  scope: specs:write
- description: ''
  flows: []
  scope: specs:publish
- description: ''
  flows: []
  scope: specs:delete
- description: ''
  flows: []
  scope: specs:branch
- description: ''
  flows: []
  scope: specs:merge
- description: ''
  flows: []
  scope: specs:review
- description: ''
  flows: []
  scope: tests:read
- description: ''
  flows: []
  scope: tests:write
- description: ''
  flows: []
  scope: tests:execute
- description: ''
  flows: []
  scope: security:read
- description: ''
  flows: []
  scope: security:write
- description: ''
  flows: []
  scope: security:execute
- description: ''
  flows: []
  scope: mock-server:read
- description: ''
  flows: []
  scope: mock-server:manage
- description: ''
  flows: []
  scope: monitoring:read
- description: ''
  flows: []
  scope: monitoring:write
- description: ''
  flows: []
  scope: gateway:read
- description: ''
  flows: []
  scope: gateway:write
- description: ''
  flows: []
  scope: gateway:deploy
- description: ''
  flows: []
  scope: catalog:read
- description: ''
  flows: []
  scope: catalog:write
- description: ''
  flows: []
  scope: docs:read
- description: ''
  flows: []
  scope: docs:write
- description: ''
  flows: []
  scope: docs:publish
- description: ''
  flows: []
  scope: docs:manage-portal
- description: ''
  flows: []
  scope: notifications:read
- description: ''
  flows: []
  scope: notifications:manage
- description: ''
  flows: []
  scope: ai:use
- description: ''
  flows: []
  scope: ai:manage
- description: ''
  flows: []
  scope: billing:read
- description: ''
  flows: []
  scope: billing:manage
- description: ''
  flows: []
  scope: org:manage-members
- description: ''
  flows: []
  scope: org:manage-teams
- description: ''
  flows: []
  scope: org:manage-settings
- description: ''
  flows: []
  scope: org:manage-security
- description: ''
  flows: []
  scope: org:manage-governance
- description: ''
  flows: []
  scope: org:delete
slug: routebase-scopes
source_filename: routebase-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-09-11'\nmethod: searched\nsource: 'https://mcp.routebase.dev/.well-known/oauth-protected-resource and\n\n  https://api.routebase.dev/.well-known/oauth-protected-resource (identical\n\n  scopes_supported list), corroborated by https://docs.routebase.dev/api-keys/\n\n  which documents the same scope strings as API-key permissions.'\ndocs: https://docs.routebase.dev/api-keys/\nmodel: 'Scopes are the granular API-key/OAuth permissions, grouped by functional area and\n\n  formatted <area>:<action>. Keys default to full access or can be restricted to a\n\n  subset of scopes and projects. OIDC identity scopes (openid, profile, email, ...)\n\n  are served separately by the auth server metadata.'\nauthorization_server: https://auth.routebase.dev/\nresource_scopes: &id001\n- scope: projects:read\n- scope: projects:write\n- scope: projects:delete\n- scope: projects:manage-members\n- scope: specs:read\n- scope: specs:write\n- scope: specs:publish\n- scope: specs:delete\n\
  - scope: specs:branch\n- scope: specs:merge\n- scope: specs:review\n- scope: tests:read\n- scope: tests:write\n- scope: tests:execute\n- scope: security:read\n- scope: security:write\n- scope: security:execute\n- scope: mock-server:read\n- scope: mock-server:manage\n- scope: monitoring:read\n- scope: monitoring:write\n- scope: gateway:read\n- scope: gateway:write\n- scope: gateway:deploy\n- scope: catalog:read\n- scope: catalog:write\n- scope: docs:read\n- scope: docs:write\n- scope: docs:publish\n- scope: docs:manage-portal\n- scope: notifications:read\n- scope: notifications:manage\n- scope: ai:use\n- scope: ai:manage\n- scope: billing:read\n- scope: billing:manage\n- scope: org:manage-members\n- scope: org:manage-teams\n- scope: org:manage-settings\n- scope: org:manage-security\n- scope: org:manage-governance\n- scope: org:delete\noidc_scopes:\n  source: https://auth.routebase.dev/.well-known/openid-configuration\n  scopes_supported:\n  - openid\n  - profile\n  - offline_access\n  -\
  \ name\n  - given_name\n  - family_name\n  - nickname\n  - email\n  - email_verified\n  - picture\n  - created_at\n  - identities\n  - phone\n  - address\nscopes: *id001\n"
source_yaml_url: https://artifacts.apis.io/routebase/scopes/routebase-scopes.yml
summary_line: 42 scopes
tags:
- API lifecycle management
- API Design
- OpenAPI
- API Documentation
- API Testing
- API Mocking
- API Monitoring
- API Security
- MCP
- AI Agents
- Developer Tools
- CI/CD
- REST
- OAuth 2.1
- SCIM
- Streamable HTTP
token_bound: false
token_urls: []
---
