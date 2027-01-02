---
authorization_urls: []
description: ''
docs: https://www.activemanage.co.uk/docs/ai-and-agents/mcp-server/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ActiveManage Scopes
name_suffix: OAuth Scopes
note: 'Scopes form a ladder: a broader scope implies the narrower ones. Capability is a ceiling; the identity''s datastore permissions still apply.'
oauth_evidence: true
overview: 'ActiveManage publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ActiveManage API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ActiveManage
provider_slug: activemanage-co-uk
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- mcp:admin
scopes:
- description: Read - look things up.
  flows: []
  scope: mcp:read
- description: Write - create and change records, and everything Read allows.
  flows: []
  scope: mcp:write
- description: Admin - everything above, plus administrative operations.
  flows: []
  scope: mcp:admin
slug: activemanage-co-uk-scopes
source_filename: activemanage-co-uk-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://www.activemanage.co.uk/docs/ai-and-agents/mcp-server/\ndocs: https://www.activemanage.co.uk/docs/ai-and-agents/mcp-server/\nnote: 'Scopes form a ladder: a broader scope implies the narrower ones. Capability is a ceiling; the identity''s\n  datastore permissions still apply.'\nscopes:\n- name: mcp:read\n  description: Read - look things up.\n- name: mcp:write\n  description: Write - create and change records, and everything Read allows.\n- name: mcp:admin\n  description: Admin - everything above, plus administrative operations.\n"
source_yaml_url: https://artifacts.apis.io/activemanage-co-uk/scopes/activemanage-co-uk-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Low-Code
- Business Applications
- Case Management
- ERP
- CRM
- MCP
- A2A
- United Kingdom
token_bound: false
token_urls: []
---
