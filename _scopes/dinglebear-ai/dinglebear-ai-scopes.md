---
api_specs:
- filename: dinglebear-ai-admin-api-openapi.yml
  format: yaml
  label: dingleBEAR Admin API
  slug: dinglebear-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-admin-api-openapi.yml
- filename: dinglebear-ai-artifacts-api-openapi.yml
  format: yaml
  label: dingleBEAR Artifacts API
  slug: dinglebear-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-artifacts-api-openapi.yml
- filename: dinglebear-ai-codex-control-api-openapi.yml
  format: yaml
  label: dingleBEAR Codex Control API
  slug: dinglebear-ai-codex-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-codex-control-api-openapi.yml
- filename: dinglebear-ai-discovery-api-openapi.yml
  format: yaml
  label: dingleBEAR Discovery API
  slug: dinglebear-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-discovery-api-openapi.yml
- filename: dinglebear-ai-exploration-api-openapi.yml
  format: yaml
  label: dingleBEAR Exploration API
  slug: dinglebear-ai-exploration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-exploration-api-openapi.yml
- filename: dinglebear-ai-graph-api-openapi.yml
  format: yaml
  label: dingleBEAR Graph API
  slug: dinglebear-ai-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-graph-api-openapi.yml
- filename: dinglebear-ai-jobs-api-openapi.yml
  format: yaml
  label: dingleBEAR Jobs API
  slug: dinglebear-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-jobs-api-openapi.yml
- filename: dinglebear-ai-memory-api-openapi.yml
  format: yaml
  label: dingleBEAR Memory API
  slug: dinglebear-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-memory-api-openapi.yml
- filename: dinglebear-ai-mobile-api-openapi.yml
  format: yaml
  label: dingleBEAR Mobile API
  slug: dinglebear-ai-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-mobile-api-openapi.yml
- filename: dinglebear-ai-projections-api-openapi.yml
  format: yaml
  label: dingleBEAR Projections API
  slug: dinglebear-ai-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-projections-api-openapi.yml
- filename: dinglebear-ai-providers-api-openapi.yml
  format: yaml
  label: dingleBEAR Providers API
  slug: dinglebear-ai-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-providers-api-openapi.yml
- filename: dinglebear-ai-rag-api-openapi.yml
  format: yaml
  label: dingleBEAR Rag API
  slug: dinglebear-ai-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-rag-api-openapi.yml
- filename: dinglebear-ai-sources-api-openapi.yml
  format: yaml
  label: dingleBEAR Sources API
  slug: dinglebear-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-sources-api-openapi.yml
- filename: dinglebear-ai-system-api-openapi.yml
  format: yaml
  label: dingleBEAR System API
  slug: dinglebear-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-system-api-openapi.yml
- filename: dinglebear-ai-uploads-api-openapi.yml
  format: yaml
  label: dingleBEAR Uploads API
  slug: dinglebear-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-uploads-api-openapi.yml
- filename: dinglebear-ai-watch-api-openapi.yml
  format: yaml
  label: dingleBEAR Watch API
  slug: dinglebear-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-watch-api-openapi.yml
authorization_urls:
- /authorize
description: ''
docs: https://github.com/dinglebear-ai/rapprise/blob/main/README.md#authentication
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: dingleBEAR Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'dingleBEAR publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the dingleBEAR API on a user''s behalf.


  Tokens are issued from /token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: dingleBEAR
provider_slug: dinglebear-ai
schemes:
- flows:
  - authorizationUrl: /authorize
    flow: authorizationCode
    tokenUrl: /token
  name: oauth2
  source: openapi/dinglebear-ai-axon-openapi.yml
scope_count: 5
scope_names:
- axon:admin
- axon:read
- axon:write
- apprise:notify
- apprise:admin
scopes:
- description: Administrative/destructive Axon REST access
  flows:
  - authorizationCode
  scope: axon:admin
- description: Authenticated Axon REST access
  flows:
  - authorizationCode
  scope: axon:read
- description: Authenticated Axon REST access
  flows:
  - authorizationCode
  scope: axon:write
- description: Apprise RMCP MCP scope (README; not in any OpenAPI)
  flows: []
  scope: apprise:notify
- description: Apprise RMCP MCP scope (README; not in any OpenAPI)
  flows: []
  scope: apprise:admin
slug: dinglebear-ai-scopes
source_filename: dinglebear-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/dinglebear-ai/rapprise/blob/main/README.md#authentication\ndocs: https://github.com/dinglebear-ai/rapprise/blob/main/README.md#authentication\nschemes:\n- name: oauth2\n  source: openapi/dinglebear-ai-axon-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /authorize\n    tokenUrl: /token\nscopes:\n- scope: axon:admin\n  description: Administrative/destructive Axon REST access\n  flows: [authorizationCode]\n  sources: [openapi/dinglebear-ai-axon-openapi.yml]\n- scope: axon:read\n  description: Authenticated Axon REST access\n  flows: [authorizationCode]\n  sources: [openapi/dinglebear-ai-axon-openapi.yml]\n- scope: axon:write\n  description: Authenticated Axon REST access\n  flows: [authorizationCode]\n  note: The Axon CLI registry (docs/reference/cli/commands.json) marks each command with requires_auth_scope (e.g. \"watch create\" requires write).\n  sources: [openapi/dinglebear-ai-axon-openapi.yml,\
  \ https://github.com/dinglebear-ai/axon/blob/main/docs/reference/cli/commands.json]\n- scope: apprise:notify\n  description: Apprise RMCP MCP scope (README; not in any OpenAPI)\n  api: dinglebear-ai:apprise-rmcp\n  sources: [https://github.com/dinglebear-ai/rapprise/blob/main/README.md]\n- scope: apprise:admin\n  description: Apprise RMCP MCP scope (README; not in any OpenAPI)\n  api: dinglebear-ai:apprise-rmcp\n  sources: [https://github.com/dinglebear-ai/rapprise/blob/main/README.md]\n"
source_yaml_url: https://artifacts.apis.io/dinglebear-ai/scopes/dinglebear-ai-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Company
- MCP
- Model Context Protocol
- Notifications
- Apprise
- Rust
- CLI
- Homelab
- Open Source
token_bound: false
token_urls:
- /token
---
