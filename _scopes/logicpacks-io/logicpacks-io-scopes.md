---
api_specs:
- filename: logicpacks-io-discover-api-openapi.yml
  format: yaml
  label: LogicPacks Discover API
  slug: logicpacks-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-discover-api-openapi.yml
- filename: logicpacks-io-fetch-api-openapi.yml
  format: yaml
  label: LogicPacks Fetch API
  slug: logicpacks-io-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-fetch-api-openapi.yml
- filename: logicpacks-io-identity-api-openapi.yml
  format: yaml
  label: LogicPacks Identity API
  slug: logicpacks-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-identity-api-openapi.yml
- filename: logicpacks-io-links-api-openapi.yml
  format: yaml
  label: LogicPacks Links API
  slug: logicpacks-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-links-api-openapi.yml
- filename: logicpacks-io-publish-api-openapi.yml
  format: yaml
  label: LogicPacks Publish API
  slug: logicpacks-io-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-publish-api-openapi.yml
- filename: logicpacks-io-review-api-openapi.yml
  format: yaml
  label: LogicPacks Review API
  slug: logicpacks-io-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-review-api-openapi.yml
- filename: logicpacks-io-share-api-openapi.yml
  format: yaml
  label: LogicPacks Share API
  slug: logicpacks-io-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-share-api-openapi.yml
- filename: logicpacks-io-spaces-api-openapi.yml
  format: yaml
  label: LogicPacks Spaces API
  slug: logicpacks-io-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-spaces-api-openapi.yml
- filename: logicpacks-io-stats-api-openapi.yml
  format: yaml
  label: LogicPacks Stats API
  slug: logicpacks-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-stats-api-openapi.yml
authorization_urls: []
description: ''
docs: https://logicpacks.io/mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: LogicPacks Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LogicPacks publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the LogicPacks API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LogicPacks
provider_slug: logicpacks-io
schemes: []
scope_count: 1
scope_names:
- packs
scopes:
- description: The single scope advertised in scopes_supported by the MCP protected-resource and authorization-server metadata; grants the signed-in @handle access to the private MCP tools (packs, invites, links, spaces, ledgers).
  flows: []
  scope: packs
slug: logicpacks-io-scopes
source_filename: logicpacks-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.logicpacks.io/.well-known/oauth-protected-resource\ndocs: https://logicpacks.io/mcp.md\nauthorization_server: https://mcp.logicpacks.io\nscopes:\n- name: packs\n  description: The single scope advertised in scopes_supported by the MCP protected-resource and authorization-server metadata; grants the signed-in @handle access to the private MCP tools (packs, invites, links, spaces, ledgers).\n  source: https://mcp.logicpacks.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/logicpacks-io/scopes/logicpacks-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Agents
- MCP
- Agent Skills
- Developer Tools
- Secrets Management
- Cloud Workspaces
- GPU Compute
- OpenAI-Compatible
- Deployment
token_bound: false
token_urls: []
---
