---
authorization_urls: []
description: ''
docs: https://www.luminik.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Luminik Scopes
name_suffix: OAuth Scopes
note: The four product scopes (read, write, external, setup) are documented on the MCP page and capped by workspace admins; the protected-resource metadata advertises only the OIDC scopes.
oauth_evidence: true
overview: 'Luminik publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Luminik API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Luminik
provider_slug: luminik-io
schemes: []
scope_count: 8
scope_names:
- read
- write
- external
- setup
- openid
- profile
- email
- offline_access
scopes:
- description: Every read tool, Lumi questions, and the status of your own proposals
  flows: []
  scope: read
- description: 'Changes that stay in Luminik: notes, tasks, qualification, people added to an event, follow-up meetings, drafts'
  flows: []
  scope: write
- description: 'Changes that leave Luminik: CRM and sequencer pushes'
  flows: []
  scope: external
- description: 'Workspace setup: tracking an event, editing the ICP'
  flows: []
  scope: setup
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: luminik-io-scopes
source_filename: luminik-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Luminik OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.luminik.io/mcp/\n- https://api.luminik.io/.well-known/oauth-protected-resource/mcp\ndocs: https://www.luminik.io/mcp/\nscopes:\n- name: read\n  description: Every read tool, Lumi questions, and the status of your own proposals\n  holders: members and admins\n  layer: Luminik MCP permission scope\n- name: write\n  description: 'Changes that stay in Luminik: notes, tasks, qualification, people added to an event, follow-up meetings, drafts'\n  holders: members and admins\n  layer: Luminik MCP permission scope\n- name: external\n  description: 'Changes that leave Luminik: CRM and sequencer pushes'\n  holders: members and admins\n  layer: Luminik MCP permission scope\n- name: setup\n  description: 'Workspace setup: tracking an event, editing the ICP'\n  holders: admins only\n  layer: Luminik MCP permission scope\n- name: openid\n  layer: OAuth scopes_supported in protected-resource metadata\n\
  - name: profile\n  layer: OAuth scopes_supported in protected-resource metadata\n- name: email\n  layer: OAuth scopes_supported in protected-resource metadata\n- name: offline_access\n  layer: OAuth scopes_supported in protected-resource metadata\nnote: The four product scopes (read, write, external, setup) are documented on the MCP page and capped by workspace admins; the protected-resource\n  metadata advertises only the OIDC scopes.\n"
source_yaml_url: https://artifacts.apis.io/luminik-io/scopes/luminik-io-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Event Marketing
- Lead Capture
- Marketing Attribution
- CRM Integration
- Sales Engagement
- MCP
- B2B Marketing
token_bound: false
token_urls: []
---
