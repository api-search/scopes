---
api_specs:
- filename: kendor-io-openapi-generated.yml
  format: yaml
  label: Kendor API
  slug: kendor-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kendor-io/openapi/_ae-authored/kendor-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://kendor.io/docs/getting-started/use-kendor-from-claude-or-chatgpt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Kendor Scopes
name_suffix: OAuth Scopes
note: scopes_supported read from the MCP server's OAuth discovery metadata (GET, HTTP 200). The descriptions are taken from the docs' statement that read tools are available to everyone and changes need consent plus an Owner or Editor role; the docs do not name the scope strings themselves.
oauth_evidence: true
overview: 'Kendor publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kendor API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kendor
provider_slug: kendor-io
schemes: []
scope_count: 2
scope_names:
- kendor.read
- kendor.write
scopes:
- description: Read access through the MCP tools (list/get screens, candidates, attempts, interviews; attempt files, terminal logs and agent transcripts when the owner allows it).
  flows: []
  scope: kendor.read
- description: Changes through the MCP tools (scheduling, creating/publishing/updating/archiving/deleting screens, inviting candidates). The docs say these need you to allow changes when you connect and to be an Owner or Editor.
  flows: []
  scope: kendor.write
slug: kendor-io-scopes
source_filename: kendor-io-scopes.yml
source_heading: OAuth Scopes
source_url: https://mcp.kendor.io/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.kendor.io/.well-known/oauth-protected-resource\nsources:\n- https://mcp.kendor.io/.well-known/oauth-protected-resource\n- https://mcp.kendor.io/.well-known/oauth-authorization-server\ndocs: https://kendor.io/docs/getting-started/use-kendor-from-claude-or-chatgpt\nnote: scopes_supported read from the MCP server's OAuth discovery metadata (GET, HTTP 200). The descriptions are taken from\n  the docs' statement that read tools are available to everyone and changes need consent plus an Owner or Editor role; the\n  docs do not name the scope strings themselves.\nscopes:\n- name: kendor.read\n  description: Read access through the MCP tools (list/get screens, candidates, attempts, interviews; attempt files, terminal\n    logs and agent transcripts when the owner allows it).\n- name: kendor.write\n  description: Changes through the MCP tools (scheduling, creating/publishing/updating/archiving/deleting screens, inviting\n\
  \    candidates). The docs say these need you to allow changes when you connect and to be an Owner or Editor.\n"
source_yaml_url: https://artifacts.apis.io/kendor-io/scopes/kendor-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Technical Hiring
- Coding Interviews
- Developer Assessment
- AI Agents
- Recruiting
- MCP
- Developer Environments
token_bound: false
token_urls: []
---
