---
authorization_urls: []
description: ''
docs: https://platform.pepper.inc/help/integrations/connect-claude-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Pepper Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Pepper publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pepper API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pepper
provider_slug: peppercontent-in
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Advertised in scopes_supported; the docs state the MCP connection is read-only.
  flows: []
  scope: read
- description: Advertised in scopes_supported; the docs state the MCP server cannot change anything (no write tools documented).
  flows: []
  scope: write
slug: peppercontent-in-scopes
source_filename: peppercontent-in-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://hub.peppercontent.io/.well-known/oauth-protected-resource\ndocs: https://platform.pepper.inc/help/integrations/connect-claude-mcp\nscopes:\n- name: read\n  description: Advertised in scopes_supported; the docs state the MCP connection is read-only.\n- name: write\n  description: Advertised in scopes_supported; the docs state the MCP server cannot change anything (no write tools\n    documented).\n"
source_yaml_url: https://artifacts.apis.io/peppercontent-in/scopes/peppercontent-in-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Content Marketing
- SEO
- Generative Engine Optimization
- AI Search
- Marketing Analytics
- MCP
token_bound: false
token_urls: []
---
