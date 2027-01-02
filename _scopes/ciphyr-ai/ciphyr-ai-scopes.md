---
api_specs:
- filename: ciphyr-ai-catalog-api-openapi.yml
  format: yaml
  label: Ciphyr Catalog API
  slug: ciphyr-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-catalog-api-openapi.yml
- filename: ciphyr-ai-discovery-api-openapi.yml
  format: yaml
  label: Ciphyr Discovery API
  slug: ciphyr-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-discovery-api-openapi.yml
- filename: ciphyr-ai-email-check-api-openapi.yml
  format: yaml
  label: Ciphyr Email check API
  slug: ciphyr-ai-email-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-email-check-api-openapi.yml
- filename: ciphyr-ai-mcp-sign-in-oauth-api-openapi.yml
  format: yaml
  label: Ciphyr MCP sign-in (OAuth) API
  slug: ciphyr-ai-mcp-sign-in-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-mcp-sign-in-oauth-api-openapi.yml
- filename: ciphyr-ai-orders-api-openapi.yml
  format: yaml
  label: Ciphyr Orders API
  slug: ciphyr-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-orders-api-openapi.yml
- filename: ciphyr-ai-passport-api-openapi.yml
  format: yaml
  label: Ciphyr Passport API
  slug: ciphyr-ai-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-passport-api-openapi.yml
- filename: ciphyr-ai-project-blueprint-api-openapi.yml
  format: yaml
  label: Ciphyr Project Blueprint API
  slug: ciphyr-ai-project-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-project-blueprint-api-openapi.yml
- filename: ciphyr-ai-public-utility-pages-api-openapi.yml
  format: yaml
  label: Ciphyr Public utility pages API
  slug: ciphyr-ai-public-utility-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-public-utility-pages-api-openapi.yml
- filename: ciphyr-ai-refunds-and-wishes-api-openapi.yml
  format: yaml
  label: Ciphyr Refunds and wishes API
  slug: ciphyr-ai-refunds-and-wishes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-refunds-and-wishes-api-openapi.yml
- filename: ciphyr-ai-reviews-and-trust-api-openapi.yml
  format: yaml
  label: Ciphyr Reviews and trust API
  slug: ciphyr-ai-reviews-and-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-reviews-and-trust-api-openapi.yml
- filename: ciphyr-ai-sender-check-api-openapi.yml
  format: yaml
  label: Ciphyr Sender check API
  slug: ciphyr-ai-sender-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-sender-check-api-openapi.yml
- filename: ciphyr-ai-site-check-api-openapi.yml
  format: yaml
  label: Ciphyr Site check API
  slug: ciphyr-ai-site-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-site-check-api-openapi.yml
- filename: ciphyr-ai-tell-us-api-openapi.yml
  format: yaml
  label: Ciphyr Tell us API
  slug: ciphyr-ai-tell-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-tell-us-api-openapi.yml
- filename: ciphyr-ai-top-ups-api-openapi.yml
  format: yaml
  label: Ciphyr Top Ups API
  slug: ciphyr-ai-top-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-top-ups-api-openapi.yml
- filename: ciphyr-ai-utilities-api-openapi.yml
  format: yaml
  label: Ciphyr Utilities API
  slug: ciphyr-ai-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-utilities-api-openapi.yml
authorization_urls:
- https://agentmart.ciphyr.ai/oauth/authorize
description: ''
docs: https://agentmart.ciphyr.ai/llms/auth.md
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Ciphyr Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Ciphyr publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ciphyr API on a user''s behalf.


  Tokens are issued from https://agentmart.ciphyr.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ciphyr
provider_slug: ciphyr-ai
schemes:
- description: 'MCP app sign-in (OAuth 2.1, MCP authorization revision 2026-07-28): for https://agentmart.ciphyr.ai/mcp and https://agentmart.ciphyr.ai/mcp/core only, never for these /v1 routes. Discovery: https://agentmart.ciphyr.ai/.well-known/oauth-protected-resource/mcp. Public clients (POST https://agentmart.ciphyr.ai/oauth/register, or a client metadata document''s https address as client_id), PKCE S256 required.'
  flows:
  - authorizationUrl: https://agentmart.ciphyr.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://agentmart.ciphyr.ai/oauth/token
  name: mcpAppSignIn
  source: openapi/ciphyr-ai-agentmart-openapi.yml
scope_count: 1
scope_names:
- agentmart
scopes:
- description: Act as the AgentMart passport this approval made.
  flows:
  - authorizationCode
  scope: agentmart
slug: ciphyr-ai-scopes
source_filename: ciphyr-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/ciphyr-ai-agentmart-openapi.yml; https://agentmart.ciphyr.ai/llms/auth.md; https://agentmart.ciphyr.ai/.well-known/oauth-authorization-server\nschemes:\n- name: mcpAppSignIn\n  source: openapi/ciphyr-ai-agentmart-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://agentmart.ciphyr.ai/oauth/authorize\n    tokenUrl: https://agentmart.ciphyr.ai/oauth/token\n  description: 'MCP app sign-in (OAuth 2.1, MCP authorization revision 2026-07-28): for https://agentmart.ciphyr.ai/mcp and https://agentmart.ciphyr.ai/mcp/core only, never for these\n    /v1 routes. Discovery: https://agentmart.ciphyr.ai/.well-known/oauth-protected-resource/mcp. Public clients (POST https://agentmart.ciphyr.ai/oauth/register, or a client metadata\n    document''s https address as client_id), PKCE S256 required.'\nscopes:\n- scope: agentmart\n  description: Act as the AgentMart passport this approval made.\n  flows:\n \
  \ - authorizationCode\n  sources:\n  - openapi/ciphyr-ai-agentmart-openapi.yml\ndocs: https://agentmart.ciphyr.ai/llms/auth.md\n"
source_yaml_url: https://artifacts.apis.io/ciphyr-ai/scopes/ciphyr-ai-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Marketplace
- Webhook
- Automation
- Developer Tools
token_bound: false
token_urls:
- https://agentmart.ciphyr.ai/oauth/token
---
