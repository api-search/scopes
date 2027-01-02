---
api_specs:
- filename: parley-accounts-api-openapi.yml
  format: yaml
  label: Parley Accounts API
  slug: parley-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-accounts-api-openapi.yml
- filename: parley-activity-api-openapi.yml
  format: yaml
  label: Parley Activity API
  slug: parley-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-activity-api-openapi.yml
- filename: parley-automations-api-openapi.yml
  format: yaml
  label: Parley Automations API
  slug: parley-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-automations-api-openapi.yml
- filename: parley-contacts-api-openapi.yml
  format: yaml
  label: Parley Contacts API
  slug: parley-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-contacts-api-openapi.yml
- filename: parley-fields-api-openapi.yml
  format: yaml
  label: Parley Fields API
  slug: parley-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-fields-api-openapi.yml
- filename: parley-files-api-openapi.yml
  format: yaml
  label: Parley Files API
  slug: parley-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-files-api-openapi.yml
- filename: parley-notes-api-openapi.yml
  format: yaml
  label: Parley Notes API
  slug: parley-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-notes-api-openapi.yml
- filename: parley-projects-api-openapi.yml
  format: yaml
  label: Parley Projects API
  slug: parley-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-projects-api-openapi.yml
- filename: parley-relationships-api-openapi.yml
  format: yaml
  label: Parley Relationships API
  slug: parley-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-relationships-api-openapi.yml
- filename: parley-sessions-api-openapi.yml
  format: yaml
  label: Parley Sessions API
  slug: parley-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-sessions-api-openapi.yml
- filename: parley-shared-spaces-api-openapi.yml
  format: yaml
  label: Parley Shared spaces API
  slug: parley-shared-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-shared-spaces-api-openapi.yml
- filename: parley-skills-api-openapi.yml
  format: yaml
  label: Parley Skills API
  slug: parley-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-skills-api-openapi.yml
- filename: parley-syncs-api-openapi.yml
  format: yaml
  label: Parley Syncs API
  slug: parley-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-syncs-api-openapi.yml
- filename: parley-tasks-api-openapi.yml
  format: yaml
  label: Parley Tasks API
  slug: parley-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-tasks-api-openapi.yml
- filename: parley-templates-api-openapi.yml
  format: yaml
  label: Parley Templates API
  slug: parley-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-templates-api-openapi.yml
- filename: parley-users-api-openapi.yml
  format: yaml
  label: Parley Users API
  slug: parley-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parley/openapi/parley-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.parley.so/ai-assistants/claude-and-chatgpt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Parley Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Parley publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Parley API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Parley
provider_slug: parley
schemes: []
scope_count: 1
scope_names:
- parley:access
scopes:
- description: Scope advertised in the MCP server's protected-resource metadata and WWW-Authenticate challenge; the connected assistant then acts as the signed-in user and sees only what that user can see.
  flows: []
  scope: parley:access
slug: parley-scopes
source_filename: parley-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Parley OAuth scopes\ngenerated: '2026-12-23'\nmethod: probed\nsource: https://api.parley.so/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.parley.so/ai-assistants/claude-and-chatgpt\napplies_to: MCP server (https://api.parley.so/mcp). The REST API itself uses Bearer API keys, not OAuth scopes.\nauthorization_servers: [https://app.parley.so]\nscopes:\n  - name: parley:access\n    description: Scope advertised in the MCP server's protected-resource metadata and WWW-Authenticate challenge; the connected assistant then acts as the signed-in user and sees only what that user can see.\n    source: https://api.parley.so/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/parley/scopes/parley-scopes.yml
summary_line: 1 scope
tags:
- Company
- Legal
- Legal Tech
- Artificial Intelligence
- Case Management
- Law Firms
- AI Agents
- MCP
token_bound: false
token_urls: []
---
