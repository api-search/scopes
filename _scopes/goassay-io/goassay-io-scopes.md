---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Assay Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Assay publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Assay API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Assay
provider_slug: goassay-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Sole scope listed in scopes_supported; grants the signed-in session access to the Assay MCP server at https://app.goassay.io/mcp, acting as the account ("From then on the session acts as you; you can disconnect it any time under Connect on the web" - README).
  flows: []
  scope: mcp
slug: goassay-io-scopes
source_filename: goassay-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.goassay.io/.well-known/oauth-authorization-server\nscopes:\n- name: mcp\n  description: Sole scope listed in scopes_supported; grants the signed-in session access to the Assay MCP server at https://app.goassay.io/mcp, acting as the account (\"From then on the session acts as you; you can disconnect it any time under Connect on the web\" - README).\n"
source_yaml_url: https://artifacts.apis.io/goassay-io/scopes/goassay-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Agents
- Marketplace
- Model Context Protocol
- Task Outsourcing
- Payments
token_bound: false
token_urls: []
---
