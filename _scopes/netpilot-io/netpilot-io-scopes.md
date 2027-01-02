---
authorization_urls: []
description: ''
docs: https://www.netpilot.io/docs/agent-route
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: NetPilot Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'NetPilot publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the NetPilot API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: NetPilot
provider_slug: netpilot-io
schemes: []
scope_count: 2
scope_names:
- netpilot:agent
- offline_access
scopes:
- description: 'NetPilot agent access: the one permission the assistant asks for; grants the connected assistant access to the NetPilot tools on your account.'
  flows: []
  scope: netpilot:agent
- description: Refresh tokens; requested in the documented Cursor configuration alongside netpilot:agent.
  flows: []
  scope: offline_access
slug: netpilot-io-scopes
source_filename: netpilot-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.netpilot.io/docs/agent-route\n- https://agent.netpilot.io/.well-known/oauth-protected-resource/mcp\n- https://clerk.netpilot.io/.well-known/oauth-authorization-server\ndocs: https://www.netpilot.io/docs/agent-route\nscopes:\n- name: netpilot:agent\n  description: 'NetPilot agent access: the one permission the assistant asks for; grants the connected assistant\n    access to the NetPilot tools on your account.'\n  source: https://agent.netpilot.io/.well-known/oauth-protected-resource/mcp\n- name: offline_access\n  description: Refresh tokens; requested in the documented Cursor configuration alongside netpilot:agent.\n  source: https://www.netpilot.io/docs/agent-route\n"
source_yaml_url: https://artifacts.apis.io/netpilot-io/scopes/netpilot-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Networking
- Network Automation
- Network Labs
- MCP
- AI Agents
- Containerlab
- Network Emulation
token_bound: false
token_urls: []
---
