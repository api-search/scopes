---
api_specs:
- filename: kivohub-ai-health-controller-api-openapi.yml
  format: yaml
  label: KivoHub Health Controller API
  slug: kivohub-ai-health-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-health-controller-api-openapi.yml
- filename: kivohub-ai-media-controller-api-openapi.yml
  format: yaml
  label: KivoHub Media Controller API
  slug: kivohub-ai-media-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-media-controller-api-openapi.yml
- filename: kivohub-ai-mensagens-api-openapi.yml
  format: yaml
  label: KivoHub Mensagens API
  slug: kivohub-ai-mensagens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-mensagens-api-openapi.yml
- filename: kivohub-ai-numeros-api-openapi.yml
  format: yaml
  label: KivoHub Números API
  slug: kivohub-ai-numeros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-numeros-api-openapi.yml
- filename: kivohub-ai-templates-api-openapi.yml
  format: yaml
  label: KivoHub Templates API
  slug: kivohub-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-templates-api-openapi.yml
- filename: kivohub-ai-webhooks-api-openapi.yml
  format: yaml
  label: KivoHub Webhooks API
  slug: kivohub-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kivohub-ai/openapi/kivohub-ai-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: KivoHub Scopes
name_suffix: OAuth Scopes
note: Scopes for the WhatsApp MCP server as served in its protected-resource metadata. The REST API keys are documented as carrying per-permission scopes (https://kivohub.ai/api-whatsapp) but the scope names for keys are not published.
oauth_evidence: true
overview: 'KivoHub publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the KivoHub API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: KivoHub
provider_slug: kivohub-ai
schemes: []
scope_count: 7
scope_names:
- numbers:read
- numbers:manage
- messages:read
- messages:send
- groups:read
- chats:organize
- reports:read
scopes:
- description: ''
  flows: []
  scope: numbers:read
- description: ''
  flows: []
  scope: numbers:manage
- description: ''
  flows: []
  scope: messages:read
- description: ''
  flows: []
  scope: messages:send
- description: ''
  flows: []
  scope: groups:read
- description: ''
  flows: []
  scope: chats:organize
- description: ''
  flows: []
  scope: reports:read
slug: kivohub-ai-scopes
source_filename: kivohub-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://wa-mcp.kivohub.ai/.well-known/oauth-protected-resource\nauthorization_server: https://wa.kivohub.ai\nresource: https://wa-mcp.kivohub.ai/mcp\nscopes:\n- name: numbers:read\n- name: numbers:manage\n- name: messages:read\n- name: messages:send\n- name: groups:read\n- name: chats:organize\n- name: reports:read\nother_resources:\n- resource: https://mcp.kivohub.ai/mcp\n  authorization_server: https://auth.kivohub.ai\n  scopes:\n  - openid\n  source: https://mcp.kivohub.ai/.well-known/oauth-protected-resource\nnote: Scopes for the WhatsApp MCP server as served in its protected-resource metadata. The REST API keys are documented as carrying per-permission\n  scopes (https://kivohub.ai/api-whatsapp) but the scope names for keys are not published.\n"
source_yaml_url: https://artifacts.apis.io/kivohub-ai/scopes/kivohub-ai-scopes.yml
summary_line: 7 scopes
tags:
- Company
- WhatsApp
- Messaging
- AI Agents
- MCP
- Legal Research
- Brazil
- Customer Service
- Chatbots
- Legislation
token_bound: false
token_urls: []
---
