---
authorization_urls: []
description: ''
docs: https://www.m-i-n-d.ai/mcp.html
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MIND Scopes
name_suffix: OAuth Scopes
note: No scopes reference page is published. These are API-key scopes named in passing in the MCP server CHANGELOG; the full set is not documented.
oauth_evidence: true
overview: 'MIND publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MIND API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MIND
provider_slug: m-i-n-d-ai
schemes: []
scope_count: 2
scope_names:
- query
- life:write
scopes:
- description: Required by GET /developer/v1/featured-minds and POST /developer/v1/featured-minds/{username}/ask|search.
  flows: []
  scope: query
- description: Required by POST /developer/v1/life/items/bulk-delete.
  flows: []
  scope: life:write
slug: m-i-n-d-ai-scopes
source_filename: m-i-n-d-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://raw.githubusercontent.com/theastraway/MIND_mcp/main/CHANGELOG.md\ndocs: https://www.m-i-n-d.ai/mcp.html\nnote: No scopes reference page is published. These are API-key scopes named in passing in the MCP server CHANGELOG; the full set is not documented.\nscopes:\n- name: query\n  description: Required by GET /developer/v1/featured-minds and POST /developer/v1/featured-minds/{username}/ask|search.\n- name: life:write\n  description: Required by POST /developer/v1/life/items/bulk-delete.\n"
source_yaml_url: https://artifacts.apis.io/m-i-n-d-ai/scopes/m-i-n-d-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- Knowledge Graph
- Second Brain
- Personal Knowledge Management
- Agent Memory
- Model Context Protocol
token_bound: false
token_urls: []
---
