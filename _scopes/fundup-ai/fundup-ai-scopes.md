---
api_specs:
- filename: fundup-ai-account-api-openapi.yml
  format: yaml
  label: Fundup AI Account API
  slug: fundup-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-account-api-openapi.yml
- filename: fundup-ai-companies-api-openapi.yml
  format: yaml
  label: Fundup AI Companies API
  slug: fundup-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-companies-api-openapi.yml
- filename: fundup-ai-legacy-api-openapi.yml
  format: yaml
  label: Fundup AI Legacy API
  slug: fundup-ai-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-legacy-api-openapi.yml
- filename: fundup-ai-signals-api-openapi.yml
  format: yaml
  label: Fundup AI Signals API
  slug: fundup-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-signals-api-openapi.yml
- filename: fundup-ai-webhooks-api-openapi.yml
  format: yaml
  label: Fundup AI Webhooks API
  slug: fundup-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundup-ai/openapi/fundup-ai-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://fundup.ai/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Fundup AI Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the MCP server only; the REST API uses API keys. Scope list read from the served RFC 9728 protected-resource and RFC 8414 authorization-server metadata.
oauth_evidence: true
overview: 'Fundup AI publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fundup AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fundup AI
provider_slug: fundup-ai
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the Fundup AI MCP server (the only scope listed in scopes_supported).
  flows: []
  scope: mcp
slug: fundup-ai-scopes
source_filename: fundup-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://fundup.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://fundup.ai/docs/mcp\nnote: OAuth applies to the MCP server only; the REST API uses API keys. Scope list read from the served RFC 9728 protected-resource and RFC 8414 authorization-server metadata.\nauthorization_server: https://fundup.ai\nresource: https://fundup.ai/mcp\nscopes:\n- name: mcp\n  description: Access to the Fundup AI MCP server (the only scope listed in scopes_supported).\n  source: https://fundup.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/fundup-ai/scopes/fundup-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Funding Data
- Sales Intelligence
- Lead Generation
- B2B Data
- MCP
- Webhook
- Startups
token_bound: false
token_urls: []
---
