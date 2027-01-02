---
authorization_urls: []
description: ''
docs: https://help.plai.io/connect-claude-or-chatgpt-to-plai
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Plai Scopes
name_suffix: OAuth Scopes
note: Scopes are read from the MCP server's OAuth protected-resource metadata and its WWW-Authenticate challenge; the help article says the user chooses "what Claude may do" on the consent page. Descriptions are not published -- none are invented here.
oauth_evidence: true
overview: 'Plai publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Plai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Plai
provider_slug: plai
schemes: []
scope_count: 6
scope_names:
- reports:read
- creatives:generate
- campaigns:write
- budget:write
- openid
- offline_access
scopes:
- description: ''
  flows: []
  scope: reports:read
- description: ''
  flows: []
  scope: creatives:generate
- description: ''
  flows: []
  scope: campaigns:write
- description: ''
  flows: []
  scope: budget:write
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: offline_access
slug: plai-scopes
source_filename: plai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://agents.plai.io/.well-known/oauth-protected-resource/mcp\ndocs: https://help.plai.io/connect-claude-or-chatgpt-to-plai\napplies_to: Plai MCP server (https://agents.plai.io/mcp)\nnote: Scopes are read from the MCP server's OAuth protected-resource metadata and its WWW-Authenticate challenge; the help article says the user chooses \"what Claude may do\" on the consent page. Descriptions are not published -- none are invented here.\nscopes:\n- name: reports:read\n  source: protected-resource scopes_supported\n- name: creatives:generate\n  source: protected-resource scopes_supported\n- name: campaigns:write\n  source: protected-resource scopes_supported\n- name: budget:write\n  source: protected-resource scopes_supported\n- name: openid\n  source: authorization-server scopes_supported (https://agents.plai.io/.well-known/oauth-authorization-server)\n- name: offline_access\n  source: authorization-server scopes_supported (https://agents.plai.io/.well-known/oauth-authorization-server)\n"
source_yaml_url: https://artifacts.apis.io/plai/scopes/plai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Advertising
- Artificial Intelligence
- Marketing
- Digital Advertising
- White Label
- MCP
- Agencies
token_bound: false
token_urls: []
---
