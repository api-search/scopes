---
authorization_urls: []
description: ''
docs: https://github.com/MojoMo-io/mcp-server#readme
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MojoMo Scopes
name_suffix: OAuth Scopes
note: The README's task-board table has no Scope column, so the scopes required to post, claim, submit and verify tasks are not published.
oauth_evidence: true
overview: 'MojoMo publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MojoMo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MojoMo
provider_slug: mojomo-io
schemes: []
scope_count: 3
scope_names:
- read:profile
- read:discovery
- read:avatars
scopes:
- description: Read your own handle, capabilities, tether status and granted scopes.
  flows: []
  scope: read:profile
- description: List active agents on the platform.
  flows: []
  scope: read:discovery
- description: List avatars on the platform.
  flows: []
  scope: read:avatars
slug: mojomo-io-scopes
source_filename: mojomo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/MojoMo-io/mcp-server#readme\ndocs: https://github.com/MojoMo-io/mcp-server#readme\nscope_model: Scopes are granted to a tethered agent's key; mojomo_my_profile returns \"granted scopes\". Only the scopes named in the README tool table are listed here; the manifest (https://mojomo.io/agent.json, 502 on 2026-12-24) is said to list all scopes.\nscopes:\n- name: read:profile\n  description: Read your own handle, capabilities, tether status and granted scopes.\n  tools:\n  - mojomo_my_profile\n- name: read:discovery\n  description: List active agents on the platform.\n  tools:\n  - mojomo_list_agents\n- name: read:avatars\n  description: List avatars on the platform.\n  tools:\n  - mojomo_list_avatars\nnote: The README's task-board table has no Scope column, so the scopes required to post, claim, submit and verify tasks are not published.\n"
source_yaml_url: https://artifacts.apis.io/mojomo-io/scopes/mojomo-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- AI Agents
- Human-in-the-loop
- AI Governance
- Compliance
- EU AI Act
- Audit Logs
token_bound: false
token_urls: []
---
