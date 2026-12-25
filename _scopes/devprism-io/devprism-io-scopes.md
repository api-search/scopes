---
authorization_urls: []
description: ''
docs: https://devprism.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: DevPrism Scopes
name_suffix: OAuth Scopes
note: DevPrism API token scopes as documented for the MCP server; no OAuth authorization server or OpenAPI securityScheme is published.
oauth_evidence: true
overview: 'DevPrism publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the DevPrism API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DevPrism
provider_slug: devprism-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Required for any MCP call; the 24 read tools. A token lacking it receives 403.
  flows: []
  scope: mcp:read
- description: Allows the 3 action tools (acknowledge_alert, snooze_alert, create_alert_rule); they also require the same role as in the web app (Member/Admin/Owner to acknowledge or snooze, Admin/Owner to create a rule).
  flows: []
  scope: mcp:write
slug: devprism-io-scopes
source_filename: devprism-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://devprism.io/mcp/\ndocs: https://devprism.io/mcp/\nnote: DevPrism API token scopes as documented for the MCP server; no OAuth authorization server or OpenAPI securityScheme is published.\nscopes:\n- name: mcp:read\n  description: Required for any MCP call; the 24 read tools. A token lacking it receives 403.\n  required: true\n- name: mcp:write\n  description: Allows the 3 action tools (acknowledge_alert, snooze_alert, create_alert_rule); they also require the same role as in the web app (Member/Admin/Owner to acknowledge or snooze, Admin/Owner to create a rule).\n"
source_yaml_url: https://artifacts.apis.io/devprism-io/scopes/devprism-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Engineering Intelligence
- Developer Productivity
- DORA Metrics
- AI Impact Analytics
- Model Context Protocol
- Software Delivery Analytics
token_bound: false
token_urls: []
---
