---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Blaze Scopes
name_suffix: OAuth Scopes
note: Scopes as advertised in the OAuth protected-resource and authorization-server metadata; the docs do not publish a scope reference page.
oauth_evidence: true
overview: 'Blaze publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Blaze API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Blaze
provider_slug: blaze-ai
schemes: []
scope_count: 4
scope_names:
- mcp:read
- mcp:write
- mcp
- offline_access
scopes:
- description: Read access to the Blaze AI MCP server (name only; no description is published).
  flows: []
  scope: mcp:read
- description: Write access to the Blaze AI MCP server (name only; no description is published).
  flows: []
  scope: mcp:write
- description: Access to the earlier Blaze MCP server (name only).
  flows: []
  scope: mcp
- description: Refresh tokens (advertised in authorization server metadata).
  flows: []
  scope: offline_access
slug: blaze-ai-scopes
source_filename: blaze-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://dfy.blaze.ai/.well-known/oauth-protected-resource ; https://api.blaze.ai/.well-known/oauth-authorization-server\nscopes:\n- name: mcp:read\n  server: https://dfy.blaze.ai/mcp\n  description: Read access to the Blaze AI MCP server (name only; no description is published).\n- name: mcp:write\n  server: https://dfy.blaze.ai/mcp\n  description: Write access to the Blaze AI MCP server (name only; no description is published).\n- name: mcp\n  server: https://app.blaze.ai/mcp\n  description: Access to the earlier Blaze MCP server (name only).\n- name: offline_access\n  server: https://app.blaze.ai\n  description: Refresh tokens (advertised in authorization server metadata).\nnote: Scopes as advertised in the OAuth protected-resource and authorization-server metadata; the docs do not publish\n  a scope reference page.\n"
source_yaml_url: https://artifacts.apis.io/blaze-ai/scopes/blaze-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Marketing
- Social Media
- Artificial Intelligence
- MCP
- Content Generation
- Small Business
- SEO
token_bound: false
token_urls: []
---
