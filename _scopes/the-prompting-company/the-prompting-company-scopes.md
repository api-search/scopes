---
api_specs:
- filename: the-prompting-company-account-api-openapi.yml
  format: yaml
  label: The Prompting Company Account API
  slug: the-prompting-company-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-account-api-openapi.yml
- filename: the-prompting-company-apps-publishing-api-openapi.yml
  format: yaml
  label: The Prompting Company Apps & Publishing API
  slug: the-prompting-company-apps-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-apps-publishing-api-openapi.yml
- filename: the-prompting-company-content-api-openapi.yml
  format: yaml
  label: The Prompting Company Content API
  slug: the-prompting-company-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-content-api-openapi.yml
- filename: the-prompting-company-knowledge-api-openapi.yml
  format: yaml
  label: The Prompting Company Knowledge API
  slug: the-prompting-company-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-knowledge-api-openapi.yml
- filename: the-prompting-company-personal-agents-api-openapi.yml
  format: yaml
  label: The Prompting Company Personal agents API
  slug: the-prompting-company-personal-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-personal-agents-api-openapi.yml
- filename: the-prompting-company-personas-api-openapi.yml
  format: yaml
  label: The Prompting Company Personas API
  slug: the-prompting-company-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-personas-api-openapi.yml
- filename: the-prompting-company-products-api-openapi.yml
  format: yaml
  label: The Prompting Company Products API
  slug: the-prompting-company-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-products-api-openapi.yml
- filename: the-prompting-company-prompts-api-openapi.yml
  format: yaml
  label: The Prompting Company Prompts API
  slug: the-prompting-company-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-prompts-api-openapi.yml
- filename: the-prompting-company-service-status-api-openapi.yml
  format: yaml
  label: The Prompting Company Service Status API
  slug: the-prompting-company-service-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-service-status-api-openapi.yml
- filename: the-prompting-company-simulations-api-openapi.yml
  format: yaml
  label: The Prompting Company Simulations API
  slug: the-prompting-company-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-simulations-api-openapi.yml
- filename: the-prompting-company-traffic-sources-api-openapi.yml
  format: yaml
  label: The Prompting Company Traffic & Sources API
  slug: the-prompting-company-traffic-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-traffic-sources-api-openapi.yml
- filename: the-prompting-company-visibility-mentions-api-openapi.yml
  format: yaml
  label: The Prompting Company Visibility & Mentions API
  slug: the-prompting-company-visibility-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-prompting-company/openapi/the-prompting-company-visibility-mentions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.promptingcompany.com/api/scopes.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: The Prompting Company Scopes
name_suffix: OAuth Scopes
note: 'The contract declares these as x-scopes on the apiKey and http-bearer schemes rather than as an oauth2 securityScheme. OAuth authorization server: https://app.promptingco.com/api/auth.'
oauth_evidence: true
overview: 'The Prompting Company publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the The Prompting Company API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: The Prompting Company
provider_slug: the-prompting-company
schemes: []
scope_count: 12
scope_names:
- content:read
- content:write
- prompts:read
- prompts:write
- simulations:read
- simulations:write
- logs:read
- analytics:read
- analytics:write
- products:read
- products:write
- mcp:api
scopes:
- description: Read site pages, markdown content, and llms.txt files
  flows: []
  scope: content:read
- description: Create, update, and delete site pages and content
  flows: []
  scope: content:write
- description: Read prompts, topics, Radar topics, prompt suggestions, and prompt analysis results
  flows: []
  scope: prompts:read
- description: Create, update, archive prompts and generate, edit, or review prompt suggestions
  flows: []
  scope: prompts:write
- description: Read agent-simulation tasks, runs, environments, and analytics
  flows: []
  scope: simulations:read
- description: Create and trigger simulation runs
  flows: []
  scope: simulations:write
- description: Read AI-traffic logs and request-level audit events
  flows: []
  scope: logs:read
- description: Read analytics aggregates, including rankings, mentions, sources, and SOV
  flows: []
  scope: analytics:read
- description: Write events to analytics
  flows: []
  scope: analytics:write
- description: Read product metadata and competitor data
  flows: []
  scope: products:read
- description: Update product settings and competitor lists
  flows: []
  scope: products:write
- description: Reserved for OAuth access tokens and cannot be granted to API keys.
  flows: []
  scope: mcp:api
slug: the-prompting-company-scopes
source_filename: the-prompting-company-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.promptingcompany.com/api/scopes.md\ndocs: https://docs.promptingcompany.com/api/scopes.md\nscopes:\n- name: content:read\n  description: Read site pages, markdown content, and llms.txt files\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: content:write\n  description: Create, update, and delete site pages and content\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: prompts:read\n  description: Read prompts, topics, Radar topics, prompt suggestions, and prompt analysis results\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: prompts:write\n  description: Create, update, archive prompts and generate, edit, or review prompt suggestions\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: simulations:read\n  description: Read agent-simulation tasks, runs, environments, and analytics\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: simulations:write\n  description: Create and trigger simulation\
  \ runs\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: logs:read\n  description: Read AI-traffic logs and request-level audit events\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: analytics:read\n  description: Read analytics aggregates, including rankings, mentions, sources, and SOV\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: analytics:write\n  description: Write events to analytics\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: products:read\n  description: Read product metadata and competitor data\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: products:write\n  description: Update product settings and competitor lists\n  applies_to:\n  - api-key\n  - oauth-bearer\n- name: mcp:api\n  description: Reserved for OAuth access tokens and cannot be granted to API keys.\n  applies_to:\n  - oauth-bearer\nnote: 'The contract declares these as x-scopes on the apiKey and http-bearer schemes rather than as an oauth2 securityScheme. OAuth authorization server:\
  \ https://app.promptingco.com/api/auth.'\n"
source_yaml_url: https://artifacts.apis.io/the-prompting-company/scopes/the-prompting-company-scopes.yml
summary_line: 12 scopes
tags:
- AI Search
- Coding Agents
- Personal Agents
- Agent Experience
- Infrastructure
- Generative Engine Optimization
- AI Visibility
- Content
- Analytics
- MCP
token_bound: false
token_urls: []
---
