---
api_specs:
- filename: toolsenabled-ai-agents-api-openapi.yml
  format: yaml
  label: ToolsEnabled Agents API
  slug: toolsenabled-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-agents-api-openapi.yml
- filename: toolsenabled-ai-ask-api-openapi.yml
  format: yaml
  label: ToolsEnabled Ask API
  slug: toolsenabled-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-ask-api-openapi.yml
- filename: toolsenabled-ai-balance-api-openapi.yml
  format: yaml
  label: ToolsEnabled Balance API
  slug: toolsenabled-ai-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-balance-api-openapi.yml
- filename: toolsenabled-ai-chat-api-openapi.yml
  format: yaml
  label: ToolsEnabled Chat API
  slug: toolsenabled-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-chat-api-openapi.yml
- filename: toolsenabled-ai-cost-example-api-openapi.yml
  format: yaml
  label: ToolsEnabled Cost Example API
  slug: toolsenabled-ai-cost-example-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-cost-example-api-openapi.yml
- filename: toolsenabled-ai-files-api-openapi.yml
  format: yaml
  label: ToolsEnabled Files API
  slug: toolsenabled-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-files-api-openapi.yml
- filename: toolsenabled-ai-keys-api-openapi.yml
  format: yaml
  label: ToolsEnabled Keys API
  slug: toolsenabled-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-keys-api-openapi.yml
- filename: toolsenabled-ai-mcp-api-openapi.yml
  format: yaml
  label: ToolsEnabled MCP API
  slug: toolsenabled-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-mcp-api-openapi.yml
- filename: toolsenabled-ai-quickstart-api-openapi.yml
  format: yaml
  label: ToolsEnabled Quickstart API
  slug: toolsenabled-ai-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-quickstart-api-openapi.yml
- filename: toolsenabled-ai-request-check-api-openapi.yml
  format: yaml
  label: ToolsEnabled Request Check API
  slug: toolsenabled-ai-request-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-request-check-api-openapi.yml
- filename: toolsenabled-ai-starting-credit-api-openapi.yml
  format: yaml
  label: ToolsEnabled Starting Credit API
  slug: toolsenabled-ai-starting-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-starting-credit-api-openapi.yml
- filename: toolsenabled-ai-toolsenabled-agent-jobs-api-openapi.yml
  format: yaml
  label: ToolsEnabled ToolsEnabled Agent Jobs API
  slug: toolsenabled-ai-toolsenabled-agent-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-toolsenabled-agent-jobs-api-openapi.yml
- filename: toolsenabled-ai-turns-api-openapi.yml
  format: yaml
  label: ToolsEnabled Turns API
  slug: toolsenabled-ai-turns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-turns-api-openapi.yml
- filename: toolsenabled-ai-usage-api-openapi.yml
  format: yaml
  label: ToolsEnabled Usage API
  slug: toolsenabled-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-usage-api-openapi.yml
- filename: toolsenabled-ai-work-api-openapi.yml
  format: yaml
  label: ToolsEnabled Work API
  slug: toolsenabled-ai-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-work-api-openapi.yml
- filename: toolsenabled-ai-top-up-api-openapi.yml
  format: yaml
  label: ToolsEnabled Top Up API
  slug: toolsenabled-ai-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-top-up-api-openapi.yml
authorization_urls: []
description: ''
docs: https://toolsenabled.ai/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ToolsEnabled Scopes
name_suffix: OAuth Scopes
note: scopes_supported advertised by the authorization server and protected-resource metadata; the docs do not describe each scope.
oauth_evidence: true
overview: 'ToolsEnabled publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ToolsEnabled API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ToolsEnabled
provider_slug: toolsenabled-ai
schemes: []
scope_count: 9
scope_names:
- workspace:work
- knowledge:read_write
- vault:use
- mcp:tools
- mcp:resources
- mcp:prompts
- tesi:ask
- tesi:work
- tesi:files
scopes:
- description: ''
  flows: []
  scope: workspace:work
- description: ''
  flows: []
  scope: knowledge:read_write
- description: ''
  flows: []
  scope: vault:use
- description: ''
  flows: []
  scope: mcp:tools
- description: ''
  flows: []
  scope: mcp:resources
- description: ''
  flows: []
  scope: mcp:prompts
- description: ''
  flows: []
  scope: tesi:ask
- description: ''
  flows: []
  scope: tesi:work
- description: ''
  flows: []
  scope: tesi:files
slug: toolsenabled-ai-scopes
source_filename: toolsenabled-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: ToolsEnabled OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://toolsenabled.ai/.well-known/oauth-authorization-server; https://toolsenabled.ai/.well-known/oauth-protected-resource\ndocs: https://toolsenabled.ai/auth.md\nscopes:\n- name: workspace:work\n  description: null\n- name: knowledge:read_write\n  description: null\n- name: vault:use\n  description: null\n- name: mcp:tools\n  description: null\n- name: mcp:resources\n  description: null\n- name: mcp:prompts\n  description: null\n- name: tesi:ask\n  description: null\n- name: tesi:work\n  description: null\n- name: tesi:files\n  description: null\nnote: scopes_supported advertised by the authorization server and protected-resource metadata; the docs do not describe each scope.\n"
source_yaml_url: https://artifacts.apis.io/toolsenabled-ai/scopes/toolsenabled-ai-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- GPU Cloud
- Developer Tools
- Agentic Payments
token_bound: false
token_urls: []
---
