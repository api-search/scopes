---
authorization_urls: []
description: ''
docs: https://docs.vimcal.com/advanced-features/mcp
flows: []
kind: oauth-scopes
layout: scope
method: derived
name: Vimcal Scopes
name_suffix: OAuth Scopes
note: Single scope taken from the MCP server's advertised OAuth metadata. The docs publish no scope reference page.
oauth_evidence: true
overview: 'Vimcal publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Vimcal API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vimcal
provider_slug: vimcal
schemes: []
scope_count: 1
scope_names:
- vimcal:calendar
scopes:
- description: Access to the user's Vimcal calendar, granted when connecting an AI client to the Vimcal MCP server ("allow Claude access to your Vimcal calendar").
  flows: []
  scope: vimcal:calendar
slug: vimcal-scopes
source_filename: vimcal-scopes.yml
source_heading: OAuth Scopes
source_url: https://mcp.vimcal.com/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: mcp/vimcal-mcp.yml\nsources:\n- https://mcp.vimcal.com/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.vimcal.com/advanced-features/mcp\nscopes:\n- name: vimcal:calendar\n  description: Access to the user's Vimcal calendar, granted when connecting an AI client to the Vimcal MCP server (\"allow Claude access to your Vimcal calendar\").\n  applies_to: https://mcp.vimcal.com/mcp\nnote: Single scope taken from the MCP server's advertised OAuth metadata. The docs publish no scope reference page.\n"
source_yaml_url: https://artifacts.apis.io/vimcal/scopes/vimcal-scopes.yml
summary_line: 1 scope
tags:
- Company
- Calendar
- Scheduling
- Productivity
- Meetings
- Artificial Intelligence
- Executive Assistants
token_bound: false
token_urls: []
---
