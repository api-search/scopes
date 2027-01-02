---
authorization_urls: []
description: ''
docs: https://openhack.com/docs/mcp/installation
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: OpenHack Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'OpenHack publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the OpenHack API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OpenHack
provider_slug: openhack
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read access to OpenHack organizations, projects, scans, findings and pentest engagements through the hosted MCP server; the only scope the protected resource advertises today.
  flows: []
  scope: mcp:read
- description: Enables the optional MCP write tools (start/cancel scans, edit findings and engagements, compliance reports). Requires service-side enablement; not exposed by the current hosted endpoint.
  flows: []
  scope: mcp:write
slug: openhack-scopes
source_filename: openhack-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: OpenHack OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://app.openhack.com/.well-known/oauth-authorization-server\ndocs: https://openhack.com/docs/mcp/installation\nscopes:\n- name: mcp:read\n  description: Read access to OpenHack organizations, projects, scans, findings and pentest engagements through\n    the hosted MCP server; the only scope the protected resource advertises today.\n  evidence: https://mcp.openhack.com/.well-known/oauth-protected-resource/mcp\n- name: mcp:write\n  description: Enables the optional MCP write tools (start/cancel scans, edit findings and engagements, compliance\n    reports). Requires service-side enablement; not exposed by the current hosted endpoint.\n  evidence: https://openhack.com/docs/mcp/tools#optional-write-tools\n"
source_yaml_url: https://artifacts.apis.io/openhack/scopes/openhack-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Security
- Application Security
- Vulnerability Management
- Penetration Testing
- AI Agents
- MCP
- Supply Chain Security
token_bound: false
token_urls: []
---
