---
api_specs:
- filename: promptloop-batches-api-openapi.yml
  format: yaml
  label: PromptLoop Batches API
  slug: promptloop-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-batches-api-openapi.yml
- filename: promptloop-company-lists-api-openapi.yml
  format: yaml
  label: PromptLoop Company Lists API
  slug: promptloop-company-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-company-lists-api-openapi.yml
- filename: promptloop-tasks-api-openapi.yml
  format: yaml
  label: PromptLoop Tasks API
  slug: promptloop-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-tasks-api-openapi.yml
- filename: promptloop-team-api-openapi.yml
  format: yaml
  label: PromptLoop Team API
  slug: promptloop-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-team-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.promptloop.com/get-started/mcp-quickstart
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: PromptLoop Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'PromptLoop publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the PromptLoop API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PromptLoop
provider_slug: promptloop
schemes: []
scope_count: 1
scope_names:
- promptloop
scopes:
- description: The single scope advertised in scopes_supported. Per the MCP Quickstart the connection is scoped to the authorizing user's team, backed by a short-lived auto-rotating team API key, and revocable from API settings.
  flows: []
  scope: promptloop
slug: promptloop-scopes
source_filename: promptloop-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: PromptLoop OAuth scopes\ngenerated: '2026-12-23'\nmethod: probed\nsource: https://www.promptloop.com/.well-known/oauth-authorization-server\napplies_to: PromptLoop MCP server (https://promptloop.com/mcp); the REST API uses an x-api-key header, not OAuth\nauthorization_server: https://www.promptloop.com\ndocs: https://docs.promptloop.com/get-started/mcp-quickstart\nscopes:\n- name: promptloop\n  description: The single scope advertised in scopes_supported. Per the MCP Quickstart the connection is scoped to the authorizing user's team, backed by a short-lived auto-rotating team API key, and revocable from API settings.\n"
source_yaml_url: https://artifacts.apis.io/promptloop/scopes/promptloop-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- Data Enrichment
- Sales Intelligence
- Web Scraping
- Go-To-Market
- Batch Processing
- MCP
token_bound: false
token_urls: []
---
