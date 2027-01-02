---
api_specs:
- filename: leadshark-io-openapi-generated.yml
  format: yaml
  label: LeadShark API
  slug: leadshark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadshark-io/openapi/_ae-authored/leadshark-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.leadshark.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: LeadShark Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LeadShark publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LeadShark API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LeadShark
provider_slug: leadshark-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read access over the Apex MCP server (advertised in scopes_supported)
  flows: []
  scope: mcp:read
- description: Write access over the Apex MCP server (advertised in scopes_supported)
  flows: []
  scope: mcp:write
slug: leadshark-io-scopes
source_filename: leadshark-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://apex.leadshark.io/.well-known/oauth-protected-resource\ndocs: https://www.leadshark.io/docs/mcp\nscopes:\n- name: mcp:read\n  description: Read access over the Apex MCP server (advertised in scopes_supported)\n- name: mcp:write\n  description: Write access over the Apex MCP server (advertised in scopes_supported)\npermission_groups:\n  note: Team keys carry per-account permission groups documented at https://www.leadshark.io/docs/api\n  groups:\n  - Read\n  - Posts\n  - Automations\n  - Engagement\n  - Outreach\n  - Settings\n"
source_yaml_url: https://artifacts.apis.io/leadshark-io/scopes/leadshark-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- LinkedIn
- Lead Generation
- Social Media Automation
- MCP
- Marketing Automation
- Webhook
token_bound: false
token_urls: []
---
