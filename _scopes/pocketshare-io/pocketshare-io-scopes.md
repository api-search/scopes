---
api_specs:
- filename: pocketshare-io-openapi-generated.yml
  format: yaml
  label: PocketShare API
  slug: pocketshare-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocketshare-io/openapi/_ae-authored/pocketshare-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://pocketshare.io/docs/reference/api/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PocketShare Scopes
name_suffix: OAuth Scopes
note: 'API-key scopes as named on the REST API reference ("Authentication: API key with <scope>"); the Host MCP guide names hubs:read, hubs:write and listings:write for OAuth/API-key sign-in.'
oauth_evidence: true
overview: 'PocketShare publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PocketShare API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PocketShare
provider_slug: pocketshare-io
schemes: []
scope_count: 7
scope_names:
- phones:read
- rentals:read
- rentals:write
- billing:read
- hubs:read
- hubs:write
- listings:write
scopes:
- description: Search and read phones (named for agent and CI keys on /docs/agents/ and /docs/cli/)
  flows: []
  scope: phones:read
- description: Read rentals, agent limits and spending limits
  flows: []
  scope: rentals:read
- description: Rent, connect, change duration or cap, record activity, end rentals; set agent and spending limits
  flows: []
  scope: rentals:write
- description: Balance, activity, top-ups, receipts and statements
  flows: []
  scope: billing:read
- description: Host hubs, phones, logs and host statements
  flows: []
  scope: hubs:read
- description: Hub enrollment tokens, pause/stop/resume hosting, wipes
  flows: []
  scope: hubs:write
- description: Save or remove a phone listing
  flows: []
  scope: listings:write
slug: pocketshare-io-scopes
source_filename: pocketshare-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pocketshare.io/docs/reference/api/\ndocs: https://pocketshare.io/docs/reference/api/\nnote: 'API-key scopes as named on the REST API reference (\"Authentication: API key with <scope>\"); the Host MCP guide names hubs:read, hubs:write and listings:write for OAuth/API-key sign-in.'\nscopes:\n- name: phones:read\n  description: Search and read phones (named for agent and CI keys on /docs/agents/ and /docs/cli/)\n- name: rentals:read\n  description: Read rentals, agent limits and spending limits\n- name: rentals:write\n  description: Rent, connect, change duration or cap, record activity, end rentals; set agent and spending limits\n- name: billing:read\n  description: Balance, activity, top-ups, receipts and statements\n- name: hubs:read\n  description: Host hubs, phones, logs and host statements\n- name: hubs:write\n  description: Hub enrollment tokens, pause/stop/resume hosting, wipes\n- name: listings:write\n  description:\
  \ Save or remove a phone listing\n"
source_yaml_url: https://artifacts.apis.io/pocketshare-io/scopes/pocketshare-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Android
- Device Cloud
- Mobile Testing
- Real Devices
- MCP
- AI Agents
- CLI
- Developer Tools
token_bound: false
token_urls: []
---
