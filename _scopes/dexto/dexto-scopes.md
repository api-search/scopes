---
api_specs:
- filename: dexto-agents-api-openapi.yml
  format: yaml
  label: Dexto Agents API
  slug: dexto-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-agents-api-openapi.yml
- filename: dexto-artifacts-api-openapi.yml
  format: yaml
  label: Dexto Artifacts API
  slug: dexto-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-artifacts-api-openapi.yml
- filename: dexto-automations-api-openapi.yml
  format: yaml
  label: Dexto Automations API
  slug: dexto-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-automations-api-openapi.yml
- filename: dexto-billing-api-openapi.yml
  format: yaml
  label: Dexto Billing API
  slug: dexto-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-billing-api-openapi.yml
- filename: dexto-data-deletions-api-openapi.yml
  format: yaml
  label: Dexto Data deletions API
  slug: dexto-data-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-data-deletions-api-openapi.yml
- filename: dexto-data-resources-api-openapi.yml
  format: yaml
  label: Dexto Data resources API
  slug: dexto-data-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-data-resources-api-openapi.yml
- filename: dexto-environments-api-openapi.yml
  format: yaml
  label: Dexto Environments API
  slug: dexto-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-environments-api-openapi.yml
- filename: dexto-files-api-openapi.yml
  format: yaml
  label: Dexto Files API
  slug: dexto-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-files-api-openapi.yml
- filename: dexto-functions-api-openapi.yml
  format: yaml
  label: Dexto Functions API
  slug: dexto-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-functions-api-openapi.yml
- filename: dexto-media-api-openapi.yml
  format: yaml
  label: Dexto Media API
  slug: dexto-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-media-api-openapi.yml
- filename: dexto-models-api-openapi.yml
  format: yaml
  label: Dexto Models API
  slug: dexto-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-models-api-openapi.yml
- filename: dexto-operator-credits-api-openapi.yml
  format: yaml
  label: Dexto Operator credits API
  slug: dexto-operator-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-operator-credits-api-openapi.yml
- filename: dexto-projects-api-openapi.yml
  format: yaml
  label: Dexto Projects API
  slug: dexto-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-projects-api-openapi.yml
- filename: dexto-sandboxes-api-openapi.yml
  format: yaml
  label: Dexto Sandboxes API
  slug: dexto-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-sandboxes-api-openapi.yml
- filename: dexto-search-api-openapi.yml
  format: yaml
  label: Dexto Search API
  slug: dexto-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-search-api-openapi.yml
- filename: dexto-secrets-api-openapi.yml
  format: yaml
  label: Dexto Secrets API
  slug: dexto-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-secrets-api-openapi.yml
- filename: dexto-sites-api-openapi.yml
  format: yaml
  label: Dexto Sites API
  slug: dexto-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-sites-api-openapi.yml
- filename: dexto-skills-api-openapi.yml
  format: yaml
  label: Dexto Skills API
  slug: dexto-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-skills-api-openapi.yml
- filename: dexto-synced-chats-api-openapi.yml
  format: yaml
  label: Dexto Synced chats API
  slug: dexto-synced-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-synced-chats-api-openapi.yml
- filename: dexto-traces-api-openapi.yml
  format: yaml
  label: Dexto Traces API
  slug: dexto-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-traces-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.dexto.ai/docs/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Dexto Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares http bearer only (no oauth2 securityScheme); the scopes below are documented in prose. REST /v1 scopes come from the API page and the bearerAuth description; MCP scopes are the scopes_supported of the protected-resource metadata the docs name as authoritative.
oauth_evidence: true
overview: 'Dexto publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dexto API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dexto
provider_slug: dexto
schemes: []
scope_count: 4
scope_names:
- cloud:read
- cloud:write
- chats:sync
- admin:credits
scopes:
- description: Read Cloud projects (Beta); reads.
  flows: []
  scope: cloud:read
- description: Build in Cloud projects (Beta); anything that changes data needs cloud:write.
  flows: []
  scope: cloud:write
- description: /v1/synced_chats takes only a person's Dexto CLI token with the chats:sync scope.
  flows: []
  scope: chats:sync
- description: /v1/admin/credit_grants requires an operator token for the admin OAuth resource with explicit admin:credits consent.
  flows: []
  scope: admin:credits
slug: dexto-scopes
source_filename: dexto-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://www.dexto.ai/docs/platform/api/\ndocs: https://www.dexto.ai/docs/mcp/\nnote: The OpenAPI declares http bearer only (no oauth2 securityScheme); the scopes below are documented in prose. REST /v1 scopes come from the API page and the bearerAuth description; MCP scopes are the scopes_supported of the protected-resource metadata the docs name as authoritative.\nscopes:\n- name: cloud:read\n  surface: rest-v1\n  description: Read Cloud projects (Beta); reads.\n- name: cloud:write\n  surface: rest-v1\n  description: Build in Cloud projects (Beta); anything that changes data needs cloud:write.\n- name: chats:sync\n  surface: rest-v1\n  description: /v1/synced_chats takes only a person's Dexto CLI token with the chats:sync scope.\n- name: admin:credits\n  surface: rest-v1\n  description: /v1/admin/credit_grants requires an operator token for the admin OAuth resource with explicit admin:credits consent.\nmcp:\n  source: https://app.dexto.ai/.well-known/oauth-protected-resource/mcp\n\
  \  status: 200\n  resource: https://app.dexto.ai/mcp\n  authorization_servers:\n  - https://app.dexto.ai\n  scopes_supported: [memories:read, memories:write, contacts:read, contacts:write, secrets:read, connectors:import, drive:read, drive:write, agents:read, approvals:read, approvals:write, sessions:read, channels:read, notifications:read, notifications:write, network:read, network:write, messages:read, messages:write, projects:read, projects:write, notes:create, notes:update, notes:delete, sessions:write, automations:read, automations:write, autobots:read, autobots:write, skills:read, skills:write, functions:read, functions:invoke, functions:write, data_resources:write, marketplace:read, marketplace:write, gigs:read, gigs:write, capabilities:read, capabilities:call, feedback:write, billing:read, artifacts:read, apps:read, apps:execute, apps:write, computers:read, computers:write, gpu:read, connections:read, connections:write, models:read, models:write, runs:read, profile:read, profile:write,\
  \ sites:read, sites:write, applications:read, applications:write]\n"
source_yaml_url: https://artifacts.apis.io/dexto/scopes/dexto-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Platform
- Automation
- CLI
- MCP
- Agent Skills
token_bound: false
token_urls: []
---
