---
authorization_urls: []
description: ''
docs: https://homaic.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Homaic Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Homaic publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Homaic API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Homaic
provider_slug: homaic-io
schemes: []
scope_count: 3
scope_names:
- mcp
- read
- add
scopes:
- description: Access to the Homaic MCP server (advertised in scopes_supported; the docs do not describe it separately).
  flows: []
  scope: mcp
- description: Read the user's Homaic home record through the read tools.
  flows: []
  scope: read
- description: Create new entries in the home record through the add tools. Docs say the user can switch Add off on the approval screen to give read access only.
  flows: []
  scope: add
slug: homaic-io-scopes
source_filename: homaic-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.homaic.io/.well-known/oauth-authorization-server\ndocs: https://homaic.io/mcp\nscopes:\n- name: mcp\n  description: Access to the Homaic MCP server (advertised in scopes_supported; the docs do not describe it separately).\n- name: read\n  description: Read the user's Homaic home record through the read tools.\n- name: add\n  description: Create new entries in the home record through the add tools. Docs say the user can switch Add off on the approval screen to give read access only.\nnotes:\n- No scope grants delete, edit of existing records, settings changes, or share-link creation; the docs state connected AI apps can never do these.\n- A connection pinned to a shared house is read-only.\n"
source_yaml_url: https://artifacts.apis.io/homaic-io/scopes/homaic-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Home Management
- MCP
- Smart Home
- Property
- Artificial Intelligence
- OAuth
token_bound: false
token_urls: []
---
