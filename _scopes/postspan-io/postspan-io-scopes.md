---
authorization_urls: []
description: ''
docs: https://postspan.io/docs/claude
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: PostSpan Scopes
name_suffix: OAuth Scopes
note: Scope names are from the served RFC 9728 / RFC 8414 metadata; descriptions are paraphrased from the docs tool sections, which do not map tools to scopes explicitly.
oauth_evidence: true
overview: 'PostSpan publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PostSpan API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PostSpan
provider_slug: postspan-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read access to the PostSpan MCP server (scopes_supported in the protected-resource and authorization-server metadata; the docs describe read-only tools that never change anything in PostSpan).
  flows: []
  scope: mcp:read
- description: Write access to the PostSpan MCP server (tools that add or change posts, images and brand settings).
  flows: []
  scope: mcp:write
slug: postspan-io-scopes
source_filename: postspan-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.postspan.io/.well-known/oauth-protected-resource/mcp\ndocs: https://postspan.io/docs/claude\nscopes:\n- name: mcp:read\n  description: Read access to the PostSpan MCP server (scopes_supported in the protected-resource and authorization-server\n    metadata; the docs describe read-only tools that never change anything in PostSpan).\n- name: mcp:write\n  description: Write access to the PostSpan MCP server (tools that add or change posts, images and brand settings).\nnote: Scope names are from the served RFC 9728 / RFC 8414 metadata; descriptions are paraphrased from the docs tool\n  sections, which do not map tools to scopes explicitly.\n"
source_yaml_url: https://artifacts.apis.io/postspan-io/scopes/postspan-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Social Media
- Social Media Management
- Scheduling
- Content Publishing
- MCP
- AI Agents
- Marketing
token_bound: false
token_urls: []
---
