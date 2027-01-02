---
api_specs:
- filename: abliteration-ai-administration-api-openapi.yml
  format: yaml
  label: Abliteration Administration API
  slug: abliteration-ai-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-administration-api-openapi.yml
- filename: abliteration-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Abliteration Chat Completions API
  slug: abliteration-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-chat-completions-api-openapi.yml
- filename: abliteration-ai-credits-api-openapi.yml
  format: yaml
  label: Abliteration Credits API
  slug: abliteration-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-credits-api-openapi.yml
- filename: abliteration-ai-health-api-openapi.yml
  format: yaml
  label: Abliteration Health API
  slug: abliteration-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-health-api-openapi.yml
- filename: abliteration-ai-messages-api-openapi.yml
  format: yaml
  label: Abliteration Messages API
  slug: abliteration-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-messages-api-openapi.yml
- filename: abliteration-ai-models-api-openapi.yml
  format: yaml
  label: Abliteration Models API
  slug: abliteration-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-models-api-openapi.yml
- filename: abliteration-ai-responses-api-openapi.yml
  format: yaml
  label: Abliteration Responses API
  slug: abliteration-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abliteration-ai/openapi/abliteration-ai-responses-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.abliteration.ai/administration/overview.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Abliteration Scopes
name_suffix: OAuth Scopes
note: Permissions granted to an organization Admin API key for the Administration API. The MCP OAuth authorization server advertises only openid and offline_access; MCP tool access follows the signed-in user role.
oauth_evidence: true
overview: 'Abliteration publishes 16 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Abliteration API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Abliteration
provider_slug: abliteration-ai
schemes: []
scope_count: 16
scope_names:
- organization:read
- projects:read
- projects:create
- project_api_keys:read
- project_api_keys:create
- project_api_keys:revoke
- admin_api_keys:read
- admin_api_keys:create
- admin_api_keys:revoke
- billing:read
- spend_limits:read
- spend_limits:write
- policies:read
- policies:write
- openid
- offline_access
scopes:
- description: Read organization metadata
  flows: []
  scope: organization:read
- description: List and retrieve projects
  flows: []
  scope: projects:read
- description: Create, rename, and archive projects
  flows: []
  scope: projects:create
- description: List and retrieve Project API keys
  flows: []
  scope: project_api_keys:read
- description: Create Project API keys
  flows: []
  scope: project_api_keys:create
- description: Revoke Project API keys
  flows: []
  scope: project_api_keys:revoke
- description: List and retrieve Admin API keys
  flows: []
  scope: admin_api_keys:read
- description: Create Admin API keys
  flows: []
  scope: admin_api_keys:create
- description: Revoke Admin API keys
  flows: []
  scope: admin_api_keys:revoke
- description: Read balances, usage, and costs
  flows: []
  scope: billing:read
- description: Read organization and project spend limits
  flows: []
  scope: spend_limits:read
- description: Set and delete organization and project spend limits
  flows: []
  scope: spend_limits:write
- description: Read policies, published versions, and effective project policies
  flows: []
  scope: policies:read
- description: Create, edit, publish, pause, resume, and delete policies
  flows: []
  scope: policies:write
- description: OpenID Connect sign-in (MCP OAuth)
  flows: []
  scope: openid
- description: Refresh tokens (MCP OAuth)
  flows: []
  scope: offline_access
slug: abliteration-ai-scopes
source_filename: abliteration-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://docs.abliteration.ai/administration/overview.md\ndocs: https://docs.abliteration.ai/administration/overview.md\nnote: Permissions granted to an organization Admin API key for the Administration API. The MCP OAuth authorization server advertises only openid and offline_access; MCP tool access follows the signed-in\n  user role.\nscopes:\n- name: organization:read\n  description: Read organization metadata\n  scheme: AdminApiKey\n- name: projects:read\n  description: List and retrieve projects\n  scheme: AdminApiKey\n- name: projects:create\n  description: Create, rename, and archive projects\n  scheme: AdminApiKey\n- name: project_api_keys:read\n  description: List and retrieve Project API keys\n  scheme: AdminApiKey\n- name: project_api_keys:create\n  description: Create Project API keys\n  scheme: AdminApiKey\n- name: project_api_keys:revoke\n  description: Revoke Project API keys\n  scheme: AdminApiKey\n- name: admin_api_keys:read\n\
  \  description: List and retrieve Admin API keys\n  scheme: AdminApiKey\n- name: admin_api_keys:create\n  description: Create Admin API keys\n  scheme: AdminApiKey\n- name: admin_api_keys:revoke\n  description: Revoke Admin API keys\n  scheme: AdminApiKey\n- name: billing:read\n  description: Read balances, usage, and costs\n  scheme: AdminApiKey\n- name: spend_limits:read\n  description: Read organization and project spend limits\n  scheme: AdminApiKey\n- name: spend_limits:write\n  description: Set and delete organization and project spend limits\n  scheme: AdminApiKey\n- name: policies:read\n  description: Read policies, published versions, and effective project policies\n  scheme: AdminApiKey\n- name: policies:write\n  description: Create, edit, publish, pause, resume, and delete policies\n  scheme: AdminApiKey\n- name: openid\n  description: OpenID Connect sign-in (MCP OAuth)\n  scheme: MCP OAuth\n  source: https://api.abliteration.ai/.well-known/oauth-protected-resource\n- name:\
  \ offline_access\n  description: Refresh tokens (MCP OAuth)\n  scheme: MCP OAuth\n  source: https://api.abliteration.ai/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/abliteration-ai/scopes/abliteration-ai-scopes.yml
summary_line: 16 scopes
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Inference
- Cybersecurity
- Red Teaming
- Guardrails
- OpenAI Compatible
- MCP
token_bound: false
token_urls: []
---
