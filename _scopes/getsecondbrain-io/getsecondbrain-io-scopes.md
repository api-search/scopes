---
authorization_urls: []
description: ''
docs: https://getsecondbrain.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Second Brain Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Second Brain publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Second Brain API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Second Brain
provider_slug: getsecondbrain-io
schemes: []
scope_count: 3
scope_names:
- notes:read
- notes:write
- offline_access
scopes:
- description: Search and read notes and skills in the one workspace chosen at connect time (search, get_note, list_recent, get_linked, list_tags, list_skills, use_skill).
  flows: []
  scope: notes:read
- description: 'Granted only when the user ticks write access on the consent page: save, update, append, link and move notes to the trash; apps can never delete a note for good.'
  flows: []
  scope: notes:write
- description: Issues refresh tokens so a connected app stays connected.
  flows: []
  scope: offline_access
slug: getsecondbrain-io-scopes
source_filename: getsecondbrain-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.getsecondbrain.io/.well-known/oauth-authorization-server\n- https://mcp.getsecondbrain.io/.well-known/oauth-protected-resource/mcp\n- https://raw.githubusercontent.com/bhushan/getsecondbrain.io/main/src/worker/auth/oauth.ts\ndocs: https://getsecondbrain.io/llms.txt\nscopes:\n- name: notes:read\n  description: Search and read notes and skills in the one workspace chosen at connect time (search, get_note, list_recent,\n    get_linked, list_tags, list_skills, use_skill).\n  tools:\n  - search\n  - get_note\n  - list_recent\n  - get_linked\n  - list_tags\n  - list_skills\n  - use_skill\n- name: notes:write\n  description: 'Granted only when the user ticks write access on the consent page: save, update, append, link and\n    move notes to the trash; apps can never delete a note for good.'\n  tools:\n  - save_note\n  - update_note\n  - append_to_note\n  - link_notes\n  - trash_note\n- name: offline_access\n  description:\
  \ Issues refresh tokens so a connected app stays connected.\n"
source_yaml_url: https://artifacts.apis.io/getsecondbrain-io/scopes/getsecondbrain-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- MCP
- AI Memory
- Notes
- Knowledge Management
- Open Source
token_bound: false
token_urls: []
---
