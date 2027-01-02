---
api_specs:
- filename: pincushion-io-openapi-generated.yml
  format: yaml
  label: Pincushion Sync Annotations REST API
  slug: pincushion-sync-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pincushion-io/openapi/_ae-authored/pincushion-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.pincushion.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pincushion Scopes
name_suffix: OAuth Scopes
note: Scope names as advertised in scopes_supported of the provider-served OAuth metadata; no per-scope descriptions are published.
oauth_evidence: true
overview: 'Pincushion publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pincushion API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pincushion
provider_slug: pincushion-io
schemes: []
scope_count: 13
scope_names:
- mcp:project.read
- mcp:pins.read
- mcp:evidence.read
- mcp:pins.claim
- mcp:pins.reply
- mcp:implementation.report
- mcp:project.configure
- mcp:pins.create
- mcp:pins.approve
- mcp:crit.run
- mcp:capture.write
- mcp:reports.write
- mcp:implementation.record
scopes:
- description: ''
  flows: []
  scope: mcp:project.read
- description: ''
  flows: []
  scope: mcp:pins.read
- description: ''
  flows: []
  scope: mcp:evidence.read
- description: ''
  flows: []
  scope: mcp:pins.claim
- description: ''
  flows: []
  scope: mcp:pins.reply
- description: ''
  flows: []
  scope: mcp:implementation.report
- description: ''
  flows: []
  scope: mcp:project.configure
- description: ''
  flows: []
  scope: mcp:pins.create
- description: ''
  flows: []
  scope: mcp:pins.approve
- description: ''
  flows: []
  scope: mcp:crit.run
- description: ''
  flows: []
  scope: mcp:capture.write
- description: ''
  flows: []
  scope: mcp:reports.write
- description: ''
  flows: []
  scope: mcp:implementation.record
slug: pincushion-io-scopes
source_filename: pincushion-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.pincushion.io/.well-known/oauth-protected-resource\n- https://www.pincushion.io/.well-known/oauth-authorization-server\ndocs: https://www.pincushion.io/mcp\nscopes:\n- name: mcp:project.read\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:pins.read\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:evidence.read\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:pins.claim\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:pins.reply\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:implementation.report\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:project.configure\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:pins.create\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:pins.approve\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:crit.run\n  surface: MCP (https://www.pincushion.io/api/mcp)\n\
  - name: mcp:capture.write\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:reports.write\n  surface: MCP (https://www.pincushion.io/api/mcp)\n- name: mcp:implementation.record\n  surface: MCP (https://www.pincushion.io/api/mcp)\nnote: Scope names as advertised in scopes_supported of the provider-served OAuth metadata; no per-scope descriptions are published.\n"
source_yaml_url: https://artifacts.apis.io/pincushion-io/scopes/pincushion-io-scopes.yml
summary_line: 13 scopes
tags:
- Company
- Visual Feedback
- MCP
- AI Coding Agents
- Website Feedback
- Design QA
- Developer Tools
- Bug Reporting
token_bound: false
token_urls: []
---
