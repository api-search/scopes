---
api_specs:
- filename: wakeagents-ai-oauth-api-openapi.yml
  format: yaml
  label: Wake OAuth API
  slug: wakeagents-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakeagents-ai/openapi/wakeagents-ai-oauth-api-openapi.yml
- filename: wakeagents-ai-wake-api-openapi.yml
  format: yaml
  label: Wake Wake API
  slug: wakeagents-ai-wake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakeagents-ai/openapi/wakeagents-ai-wake-api-openapi.yml
authorization_urls:
- https://wakeagents.ai/oauth/authorize
description: ''
docs: https://wakeagents.ai/wake/docs/api
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Wake Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Wake publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wake API on a user''s behalf.


  Tokens are issued from https://wakeagents.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wake
provider_slug: wakeagents-ai
schemes:
- description: Sign in as the site's owner (authorization code with PKCE S256; clients register at /oauth/register). The access token is a desk API key the owner can revoke.
  flows:
  - authorizationUrl: https://wakeagents.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://wakeagents.ai/oauth/token
  name: oauth2
  source: openapi/wakeagents-ai-openapi.yml
scope_count: 1
scope_names:
- desk
scopes:
- description: Read and act on one Wake desk
  flows:
  - authorizationCode
  scope: desk
slug: wakeagents-ai-scopes
source_filename: wakeagents-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://wakeagents.ai/.well-known/oauth-protected-resource\n- openapi/wakeagents-ai-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/wakeagents-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://wakeagents.ai/oauth/authorize\n    tokenUrl: https://wakeagents.ai/oauth/token\n  description: Sign in as the site's owner (authorization code with PKCE S256; clients register at /oauth/register). The access token is a desk API key the owner can revoke.\nscopes:\n- scope: desk\n  description: Read and act on one Wake desk\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wakeagents-ai-openapi.yml\n  note: scopes_supported [\"desk\"] in the RFC 9728 protected resource metadata; one key or token reads exactly one desk (one host).\ndocs: https://wakeagents.ai/wake/docs/api\n"
source_yaml_url: https://artifacts.apis.io/wakeagents-ai/scopes/wakeagents-ai-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Agent Readiness
- Agent Analytics
- AI Agents
- MCP
- Web Analytics
- E-Commerce
- Developer Tools
token_bound: false
token_urls:
- https://wakeagents.ai/oauth/token
---
