---
api_specs:
- filename: asteroid-agent-profile-pools-api-openapi.yml
  format: yaml
  label: Asteroid Agent Profile Pools API
  slug: asteroid-agent-profile-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agent-profile-pools-api-openapi.yml
- filename: asteroid-agent-profiles-api-openapi.yml
  format: yaml
  label: Asteroid Agent Profiles API
  slug: asteroid-agent-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agent-profiles-api-openapi.yml
- filename: asteroid-agents-api-openapi.yml
  format: yaml
  label: Asteroid Agents API
  slug: asteroid-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-agents-api-openapi.yml
- filename: asteroid-context-api-openapi.yml
  format: yaml
  label: Asteroid Context API
  slug: asteroid-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-context-api-openapi.yml
- filename: asteroid-documentation-api-openapi.yml
  format: yaml
  label: Asteroid Documentation API
  slug: asteroid-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-documentation-api-openapi.yml
- filename: asteroid-execution-api-openapi.yml
  format: yaml
  label: Asteroid Execution API
  slug: asteroid-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-execution-api-openapi.yml
- filename: asteroid-files-api-openapi.yml
  format: yaml
  label: Asteroid Files API
  slug: asteroid-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-files-api-openapi.yml
- filename: asteroid-profile-groups-api-openapi.yml
  format: yaml
  label: Asteroid Profile Groups API
  slug: asteroid-profile-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-profile-groups-api-openapi.yml
- filename: asteroid-profiles-api-openapi.yml
  format: yaml
  label: Asteroid Profiles API
  slug: asteroid-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-profiles-api-openapi.yml
- filename: asteroid-schema-api-openapi.yml
  format: yaml
  label: Asteroid Schema API
  slug: asteroid-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-schema-api-openapi.yml
- filename: asteroid-secrets-api-openapi.yml
  format: yaml
  label: Asteroid Secrets API
  slug: asteroid-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-secrets-api-openapi.yml
- filename: asteroid-vault-api-openapi.yml
  format: yaml
  label: Asteroid Vault API
  slug: asteroid-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-vault-api-openapi.yml
- filename: asteroid-webhooks-api-openapi.yml
  format: yaml
  label: Asteroid Webhooks API
  slug: asteroid-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-webhooks-api-openapi.yml
- filename: asteroid-workflow-versions-api-openapi.yml
  format: yaml
  label: Asteroid Workflow Versions API
  slug: asteroid-workflow-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-workflow-versions-api-openapi.yml
- filename: asteroid-workflows-api-openapi.yml
  format: yaml
  label: Asteroid Workflows API
  slug: asteroid-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asteroid/openapi/asteroid-workflows-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Asteroid Scopes
name_suffix: OAuth Scopes
note: Scopes advertised in the authorization server metadata for the MCP server's OAuth flow. They are OpenID Connect identity scopes only; the docs publish no fine-grained API permission scopes, and the REST API uses an organization-wide X-Api-Key.
oauth_evidence: true
overview: 'Asteroid publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Asteroid API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Asteroid
provider_slug: asteroid
schemes: []
scope_count: 4
scope_names:
- openid
- email
- profile
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: The user's email address.
  flows: []
  scope: email
- description: The user's basic profile.
  flows: []
  scope: profile
- description: A refresh token for long-lived MCP client sessions.
  flows: []
  scope: offline_access
slug: asteroid-scopes
source_filename: asteroid-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Asteroid OAuth scopes\ngenerated: '2026-12-09'\nmethod: probed\nsource: https://mcp.asteroid.ai/.well-known/oauth-authorization-server\nsurface: https://mcp.asteroid.ai/mcp\nauthorization_server: https://login.asteroid.ai\nnote: Scopes advertised in the authorization server metadata for the MCP server's OAuth flow. They are OpenID Connect identity scopes only; the docs publish no fine-grained API permission scopes, and the REST API uses an organization-wide X-Api-Key.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: email\n  description: The user's email address.\n- name: profile\n  description: The user's basic profile.\n- name: offline_access\n  description: A refresh token for long-lived MCP client sessions.\n"
source_yaml_url: https://artifacts.apis.io/asteroid/scopes/asteroid-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Browser Automation
- Computer Use
- AI Agents
- Healthcare
- Workflow Automation
- Prior Authorization
- MCP
token_bound: false
token_urls: []
---
