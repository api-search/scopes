---
authorization_urls: []
description: ''
docs: https://help.hellobutter.io/integrations/connect-ai-tools/index.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Butter Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Butter publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Butter API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Butter
provider_slug: hellobutter-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read access to the hosted Butter MCP server (listed in scopes_supported; the provider publishes no per-scope description).
  flows: []
  scope: mcp:read
- description: Write access to the hosted Butter MCP server (listed in scopes_supported; the provider publishes no per-scope description).
  flows: []
  scope: mcp:write
slug: hellobutter-io-scopes
source_filename: hellobutter-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.hellobutter.io/.well-known/oauth-protected-resource\ndocs: https://help.hellobutter.io/integrations/connect-ai-tools/index.md\nscopes:\n- name: mcp:read\n  description: Read access to the hosted Butter MCP server (listed in scopes_supported; the provider publishes no per-scope description).\n  source: https://mcp.hellobutter.io/.well-known/oauth-protected-resource\n- name: mcp:write\n  description: Write access to the hosted Butter MCP server (listed in scopes_supported; the provider publishes no per-scope description).\n  source: https://mcp.hellobutter.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/hellobutter-io/scopes/hellobutter-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Social Media
- Video
- Content Automation
- Short-Form Video
- MCP
- Marketing
token_bound: false
token_urls: []
---
