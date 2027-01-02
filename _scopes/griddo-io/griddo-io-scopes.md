---
authorization_urls: []
description: ''
docs: https://docs.griddo.io/mcp/conectar/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Griddo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Griddo publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Griddo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Griddo
provider_slug: griddo-io
schemes: []
scope_count: 4
scope_names:
- mcp:read
- mcp:write
- mcp:tools
- mcp:resources
scopes:
- description: Look-up access to the Griddo DXP MCP (list/search pages, content, users).
  flows: []
  scope: mcp:read
- description: Permission to make changes via the Griddo DXP MCP; also required for get_page, get_content and get_user, which Griddo authorizes as writes (per the tools docs).
  flows: []
  scope: mcp:write
- description: ''
  flows: []
  scope: mcp:tools
- description: ''
  flows: []
  scope: mcp:resources
slug: griddo-io-scopes
source_filename: griddo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.griddo.io/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.griddo.io/mcp/conectar/\nscopes:\n- name: mcp:read\n  description: Look-up access to the Griddo DXP MCP (list/search pages, content, users).\n  resource: https://mcp.griddo.io/mcp\n- name: mcp:write\n  description: Permission to make changes via the Griddo DXP MCP; also required for get_page, get_content and get_user, which Griddo authorizes as writes (per the tools docs).\n  resource: https://mcp.griddo.io/mcp\n- name: mcp:tools\n  resource: https://api.atlas.griddo.io/mcp\n  source: https://api.atlas.griddo.io/.well-known/oauth-protected-resource/mcp\n- name: mcp:resources\n  resource: https://api.atlas.griddo.io/mcp\n  source: https://api.atlas.griddo.io/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/griddo-io/scopes/griddo-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Content Management
- Headless CMS
- Digital Experience Platform
- Higher Education
- MCP
- Universities
token_bound: false
token_urls: []
---
