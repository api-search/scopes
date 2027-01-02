---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Plek Scopes
name_suffix: OAuth Scopes
note: Plek publishes no scopes reference page; values are read verbatim from its served OAuth metadata.
oauth_evidence: true
overview: 'Plek publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Plek API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Plek
provider_slug: plek-ai
schemes: []
scope_count: 1
scope_names:
- https://mcp.plek.ai/mcp/read
scopes:
- description: Read access to the Plek MCP server (the only scope advertised in scopes_supported by both the authorization-server and protected-resource metadata).
  flows: []
  scope: https://mcp.plek.ai/mcp/read
slug: plek-ai-scopes
source_filename: plek-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://app.plek.ai/.well-known/oauth-authorization-server\n- https://mcp.plek.ai/.well-known/oauth-protected-resource/mcp\nscopes:\n- name: https://mcp.plek.ai/mcp/read\n  description: Read access to the Plek MCP server (the only scope advertised in scopes_supported by both the authorization-server and protected-resource metadata).\n  resource: https://mcp.plek.ai/mcp\nnote: Plek publishes no scopes reference page; values are read verbatim from its served OAuth metadata.\n"
source_yaml_url: https://artifacts.apis.io/plek-ai/scopes/plek-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Private Equity
- Workforce Analytics
- Organizational Design
- Artificial Intelligence
- Compensation Benchmarking
token_bound: false
token_urls: []
---
