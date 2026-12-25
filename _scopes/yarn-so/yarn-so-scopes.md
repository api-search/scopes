---
authorization_urls: []
description: ''
docs: https://docs.yarn.so/mcp/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Yarn Scopes
name_suffix: OAuth Scopes
note: Only the MCP server is OAuth-protected; its RFC 9728 metadata advertises a single scope. The docs do not publish a scopes reference. Access is workspace-scoped per connection ("It uses the workspace you picked when you signed in").
oauth_evidence: true
overview: 'Yarn publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Yarn API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Yarn
provider_slug: yarn-so
schemes: []
scope_count: 1
scope_names:
- yarn
scopes:
- description: Single scope advertised in scopes_supported; the assistant "sees what you see in Yarn" in the chosen workspace.
  flows: []
  scope: yarn
slug: yarn-so-scopes
source_filename: yarn-so-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.yarn.so/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.yarn.so/mcp/connect\nnote: Only the MCP server is OAuth-protected; its RFC 9728 metadata advertises a single scope. The docs do not publish a scopes reference. Access is workspace-scoped per connection (\"It uses the workspace you picked when you signed in\").\nscopes:\n- name: yarn\n  description: Single scope advertised in scopes_supported; the assistant \"sees what you see in Yarn\" in the chosen workspace.\n  api: Yarn MCP Server\n"
source_yaml_url: https://artifacts.apis.io/yarn-so/scopes/yarn-so-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Video
- Video Generation
- Product Demos
- Go-To-Market
- Sales Enablement
- MCP
- Generative AI
token_bound: false
token_urls: []
---
