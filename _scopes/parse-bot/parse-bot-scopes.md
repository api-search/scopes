---
api_specs:
- filename: parse-bot-dispatch-api-openapi.yml
  format: yaml
  label: Parse Dispatch API
  slug: parse-bot-dispatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-dispatch-api-openapi.yml
- filename: parse-bot-execute-api-openapi.yml
  format: yaml
  label: Parse Execute API
  slug: parse-bot-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-execute-api-openapi.yml
- filename: parse-bot-export-api-openapi.yml
  format: yaml
  label: Parse Export API
  slug: parse-bot-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-export-api-openapi.yml
- filename: parse-bot-marketplace-api-openapi.yml
  format: yaml
  label: Parse Marketplace API
  slug: parse-bot-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-marketplace-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.parse.bot/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Parse Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares only ApiKeyAuth; OAuth 2.1 + PKCE applies to the MCP server and CLI browser login.
oauth_evidence: true
overview: 'Parse publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Parse API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Parse
provider_slug: parse-bot
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the hosted Parse MCP server (https://api.parse.bot/mcp); the only value in scopes_supported
  flows: []
  scope: mcp
slug: parse-bot-scopes
source_filename: parse-bot-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Parse OAuth scopes\ngenerated: '2026-12-23'\nmethod: probed\nsource: https://api.parse.bot/.well-known/oauth-authorization-server\ndocs: https://docs.parse.bot/mcp\nscopes:\n- name: mcp\n  description: Access to the hosted Parse MCP server (https://api.parse.bot/mcp); the only value in scopes_supported\n  surface: mcp\nnote: The REST OpenAPI declares only ApiKeyAuth; OAuth 2.1 + PKCE applies to the MCP server and CLI browser login.\n"
source_yaml_url: https://artifacts.apis.io/parse-bot/scopes/parse-bot-scopes.yml
summary_line: 1 scope
tags:
- Company
- Web Scraping
- Data Extraction
- API Generation
- MCP
- AI Agents
- Marketplace
token_bound: false
token_urls: []
---
