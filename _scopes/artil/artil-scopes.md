---
api_specs:
- filename: artil-access-api-openapi.yml
  format: yaml
  label: Artil Access API
  slug: artil-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-access-api-openapi.yml
- filename: artil-addresses-api-openapi.yml
  format: yaml
  label: Artil Addresses API
  slug: artil-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-addresses-api-openapi.yml
- filename: artil-agents-api-openapi.yml
  format: yaml
  label: Artil Agents API
  slug: artil-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-agents-api-openapi.yml
- filename: artil-channels-api-openapi.yml
  format: yaml
  label: Artil Channels API
  slug: artil-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-channels-api-openapi.yml
- filename: artil-connections-api-openapi.yml
  format: yaml
  label: Artil Connections API
  slug: artil-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-connections-api-openapi.yml
- filename: artil-events-api-openapi.yml
  format: yaml
  label: Artil Events API
  slug: artil-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-events-api-openapi.yml
- filename: artil-me-api-openapi.yml
  format: yaml
  label: Artil Me API
  slug: artil-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-me-api-openapi.yml
- filename: artil-messages-api-openapi.yml
  format: yaml
  label: Artil Messages API
  slug: artil-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-messages-api-openapi.yml
- filename: artil-team-api-openapi.yml
  format: yaml
  label: Artil Team API
  slug: artil-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-team-api-openapi.yml
- filename: artil-tokens-api-openapi.yml
  format: yaml
  label: Artil Tokens API
  slug: artil-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-tokens-api-openapi.yml
- filename: artil-webhooks-api-openapi.yml
  format: yaml
  label: Artil Webhooks API
  slug: artil-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-webhooks-api-openapi.yml
authorization_urls:
- https://mcp.artil.ai/oauth/authorize
description: ''
docs: https://docs.artil.ai/api
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Artil Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Artil publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Artil API on a user''s behalf.


  Tokens are issued from https://mcp.artil.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Artil
provider_slug: artil
schemes:
- flows:
  - authorizationUrl: https://mcp.artil.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.artil.ai/oauth/token
  name: oauth
  source: openapi/artil-openapi.yml
scope_count: 1
scope_names:
- agent
scopes:
- description: Act as the agent chosen at sign-in
  flows:
  - authorizationCode
  scope: agent
slug: artil-scopes
source_filename: artil-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource:\n- https://docs.artil.ai/api.md\n- openapi/artil-openapi.yml\nschemes:\n- name: oauth\n  source: openapi/artil-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.artil.ai/oauth/authorize\n    tokenUrl: https://mcp.artil.ai/oauth/token\nscopes:\n- scope: agent\n  description: Act as the agent chosen at sign-in\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/artil-openapi.yml\n  note: 'Per the API overview: an access token from the MCP server''s OAuth sign-in, with the agent scope, acts as the agent chosen at sign-in.'\ndocs: https://docs.artil.ai/api\n"
source_yaml_url: https://artifacts.apis.io/artil/scopes/artil-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- AI Agents
- Email
- SMS
- Messaging
- MCP
- Webhook
- Agent Infrastructure
token_bound: false
token_urls:
- https://mcp.artil.ai/oauth/token
---
