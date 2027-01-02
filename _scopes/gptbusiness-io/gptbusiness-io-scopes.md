---
authorization_urls: []
description: ''
docs: https://gptbusiness.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GPT Business Scopes
name_suffix: OAuth Scopes
note: Scopes listed in the authorization-server metadata for https://mcp.gptbusiness.io/mcp. A separate metadata document at https://api.gptbusiness.io/.well-known/oauth-authorization-server lists scopes mcp and mcp:read for the api.gptbusiness.io resource.
oauth_evidence: true
overview: 'GPT Business publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GPT Business API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GPT Business
provider_slug: gptbusiness-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- mcp:call
scopes:
- description: Read business data (agent card); "read your workspace" (MCP connector page).
  flows: []
  scope: mcp:read
- description: Create tasks and drafts (agent card); "propose changes that a person approves" (MCP connector page).
  flows: []
  scope: mcp:write
- description: Prepare and start approved calls (agent card).
  flows: []
  scope: mcp:call
slug: gptbusiness-io-scopes
source_filename: gptbusiness-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.gptbusiness.io/.well-known/oauth-authorization-server\ndocs: https://gptbusiness.io/mcp/\nscopes:\n- name: mcp:read\n  description: Read business data (agent card); \"read your workspace\" (MCP connector page).\n  evidence: https://gptbusiness.io/mcp/\n- name: mcp:write\n  description: Create tasks and drafts (agent card); \"propose changes that a person approves\" (MCP connector page).\n  evidence: https://gptbusiness.io/mcp/\n- name: mcp:call\n  description: Prepare and start approved calls (agent card).\n  evidence: https://mcp.gptbusiness.io/.well-known/agent-card.json\nnote: Scopes listed in the authorization-server metadata for https://mcp.gptbusiness.io/mcp. A separate metadata document at https://api.gptbusiness.io/.well-known/oauth-authorization-server lists scopes mcp and mcp:read for the api.gptbusiness.io resource.\n"
source_yaml_url: https://artifacts.apis.io/gptbusiness-io/scopes/gptbusiness-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- AI Receptionist
- CRM
- Small Business
- MCP
- Home Services
- Scheduling
token_bound: false
token_urls: []
---
