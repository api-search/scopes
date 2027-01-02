---
authorization_urls: []
description: ''
docs: https://docs.chaplet.io/plans/mcp-drafts
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Chaplet Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Chaplet publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Chaplet API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Chaplet
provider_slug: chaplet-io
schemes: []
scope_count: 4
scope_names:
- read
- write
- plan
- execute
scopes:
- description: List computers, groups, jobs, alerts, changes, scripts and rules. Read a computer’s inventory, network and event log.
  flows: []
  scope: read
- description: 'Write records: stop or resolve an alert, change a workspace, site or computer record, tag computers. These change no computer.'
  flows: []
  scope: write
- description: 'Prepare changes for a person to run: drafts wait until a signed-in person presses Run.'
  flows: []
  scope: plan
- description: Runs changes and opens remote sessions itself, without waiting for a person.
  flows: []
  scope: execute
slug: chaplet-io-scopes
source_filename: chaplet-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Chaplet OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://app.chaplet.io/.well-known/oauth-protected-resource; https://docs.chaplet.io/plans/mcp-drafts\ndocs: https://docs.chaplet.io/plans/mcp-drafts\nscopes:\n- name: read\n  description: List computers, groups, jobs, alerts, changes, scripts and rules. Read a computer’s inventory, network and event log.\n- name: write\n  description: 'Write records: stop or resolve an alert, change a workspace, site or computer record, tag computers. These change no computer.'\n- name: plan\n  description: 'Prepare changes for a person to run: drafts wait until a signed-in person presses Run.'\n- name: execute\n  description: Runs changes and opens remote sessions itself, without waiting for a person.\n"
source_yaml_url: https://artifacts.apis.io/chaplet-io/scopes/chaplet-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- RMM
- Device Management
- IT Management
- Remote Desktop
- MCP
- AI Assistant
- Endpoint Management
token_bound: false
token_urls: []
---
