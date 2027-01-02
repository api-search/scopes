---
api_specs:
- filename: kadmo-ai-account-api-openapi.yml
  format: yaml
  label: Kadmo Account API
  slug: kadmo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-account-api-openapi.yml
- filename: kadmo-ai-catalog-api-openapi.yml
  format: yaml
  label: Kadmo Catalog API
  slug: kadmo-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-catalog-api-openapi.yml
- filename: kadmo-ai-jobs-api-openapi.yml
  format: yaml
  label: Kadmo Jobs API
  slug: kadmo-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-jobs-api-openapi.yml
- filename: kadmo-ai-tasks-api-openapi.yml
  format: yaml
  label: Kadmo Tasks API
  slug: kadmo-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-tasks-api-openapi.yml
- filename: kadmo-ai-webhooks-api-openapi.yml
  format: yaml
  label: Kadmo Webhooks API
  slug: kadmo-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.kadmo.ai/mcp/overview#oauth-or-a-personal-token
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Kadmo Scopes
name_suffix: OAuth Scopes
note: 'The REST API (app.kadmo.ai/api/v1) does not use OAuth: it accepts only API tokens (kadmo_api_...).'
oauth_evidence: true
overview: 'Kadmo publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kadmo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kadmo
provider_slug: kadmo-ai
schemes: []
scope_count: 2
scope_names:
- mcp
- app
scopes:
- description: The single scope an MCP client is granted; the client can do everything the member's role allows on the account (no narrower token).
  flows: []
  scope: mcp
- description: Advertised in scopes_supported of the authorization server metadata; not described in the docs.
  flows: []
  scope: app
slug: kadmo-ai-scopes
source_filename: kadmo-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.kadmo.ai/.well-known/oauth-authorization-server\n- https://app.kadmo.ai/.well-known/oauth-protected-resource\n- https://docs.kadmo.ai/mcp/overview.md\ndocs: https://docs.kadmo.ai/mcp/overview#oauth-or-a-personal-token\nscopes:\n- name: mcp\n  description: The single scope an MCP client is granted; the client can do everything the member's role allows on the account (no narrower token).\n  surface: https://app.kadmo.ai/mcp\n- name: app\n  description: Advertised in scopes_supported of the authorization server metadata; not described in the docs.\n  surface: https://app.kadmo.ai\nnote: 'The REST API (app.kadmo.ai/api/v1) does not use OAuth: it accepts only API tokens (kadmo_api_...).'\n"
source_yaml_url: https://artifacts.apis.io/kadmo-ai/scopes/kadmo-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Agents
- AI Coding Agents
- Developer Tools
- MCP
- Automation
- Workflows
- Webhook
token_bound: false
token_urls: []
---
