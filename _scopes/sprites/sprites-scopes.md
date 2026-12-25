---
authorization_urls: []
description: ''
docs: https://www.sprites.ai/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Sprites Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Sprites publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sprites API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sprites
provider_slug: sprites
schemes: []
scope_count: 2
scope_names:
- sprites.read
- sprites.write
scopes:
- description: Read access to the Sprites workspace via the MCP server (scope listed in scopes_supported of the protected-resource metadata).
  flows: []
  scope: sprites.read
- description: Write access via the MCP server; every write to a live account is proposed as an approval and applied only when the user approves (per https://www.sprites.ai/mcp).
  flows: []
  scope: sprites.write
slug: sprites-scopes
source_filename: sprites-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://mcp.sprites.ai/.well-known/oauth-protected-resource\ndocs: https://www.sprites.ai/mcp\nscopes:\n- name: sprites.read\n  description: Read access to the Sprites workspace via the MCP server (scope listed in scopes_supported of the protected-resource metadata).\n- name: sprites.write\n  description: Write access via the MCP server; every write to a live account is proposed as an approval and applied only when the user approves (per https://www.sprites.ai/mcp).\n"
source_yaml_url: https://artifacts.apis.io/sprites/scopes/sprites-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Advertising
- Artificial Intelligence
- AI Agents
- Marketing Automation
- Video Ads
- MCP
token_bound: false
token_urls: []
---
