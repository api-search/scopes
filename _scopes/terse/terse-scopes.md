---
api_specs:
- filename: terse-access-api-openapi.yml
  format: yaml
  label: Terse Access API
  slug: terse-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-access-api-openapi.yml
- filename: terse-actors-api-openapi.yml
  format: yaml
  label: Terse Actors API
  slug: terse-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-actors-api-openapi.yml
- filename: terse-deployments-api-openapi.yml
  format: yaml
  label: Terse Deployments API
  slug: terse-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-deployments-api-openapi.yml
- filename: terse-discovery-api-openapi.yml
  format: yaml
  label: Terse Discovery API
  slug: terse-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-discovery-api-openapi.yml
- filename: terse-observability-api-openapi.yml
  format: yaml
  label: Terse Observability API
  slug: terse-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-observability-api-openapi.yml
- filename: terse-sessions-api-openapi.yml
  format: yaml
  label: Terse Sessions API
  slug: terse-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-sessions-api-openapi.yml
- filename: terse-websockets-api-openapi.yml
  format: yaml
  label: Terse WebSockets API
  slug: terse-websockets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terse/openapi/terse-websockets-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.useterse.ai/reference/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Terse Scopes
name_suffix: OAuth Scopes
note: Scopes are the scopes_supported published by the Terse sign-in authorization server that the MCP protected-resource document names; they are identity scopes, not per-resource API permissions.
oauth_evidence: true
overview: 'Terse publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Terse API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Terse
provider_slug: terse
schemes: []
scope_count: 4
scope_names:
- openid
- email
- profile
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Email address claim
  flows: []
  scope: email
- description: Profile claims
  flows: []
  scope: profile
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: terse-scopes
source_filename: terse-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Terse OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://signin.useterse.ai/.well-known/oauth-authorization-server\ndocs: https://docs.useterse.ai/reference/mcp\nauthorization_server: https://signin.useterse.ai\nresource: https://api.useterse.ai/mcp\ngrant_types:\n- authorization_code\n- refresh_token\n- urn:ietf:params:oauth:grant-type:device_code\n- urn:ietf:params:oauth:grant-type:token-exchange\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: email\n  description: Email address claim\n- name: profile\n  description: Profile claims\n- name: offline_access\n  description: Refresh tokens\nnote: Scopes are the scopes_supported published by the Terse sign-in authorization server that the MCP protected-resource document names; they are identity scopes, not per-resource API permissions.\n"
source_yaml_url: https://artifacts.apis.io/terse/scopes/terse-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Durable Actors
- Serverless
- Stateful Computing
- AI Agents
- WebSocket
- Multiplayer
- Developer Tools
- MCP
- Open Source
token_bound: false
token_urls: []
---
