---
authorization_urls: []
description: ''
docs: https://joovoice.com/api#tools
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: JooVoice Scopes
name_suffix: OAuth Scopes
note: Scope names come from the OAuth metadata. The provider publishes no scope descriptions; tools lists the published tool schemas that name each scope.
oauth_evidence: true
overview: 'JooVoice publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the JooVoice API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: JooVoice
provider_slug: joovoice-com
schemes: []
scope_count: 7
scope_names:
- account:read
- account:settings
- tasks:read
- tasks:prepare
- tasks:answer
- calls:end
- tasks:approve
scopes:
- description: ''
  flows: []
  scope: account:read
- description: ''
  flows: []
  scope: account:settings
- description: ''
  flows: []
  scope: tasks:read
- description: ''
  flows: []
  scope: tasks:prepare
- description: ''
  flows: []
  scope: tasks:answer
- description: ''
  flows: []
  scope: calls:end
- description: ''
  flows: []
  scope: tasks:approve
slug: joovoice-com-scopes
source_filename: joovoice-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.joovoice.com/.well-known/oauth-authorization-server\n- https://app.joovoice.com/.well-known/oauth-protected-resource/mcp\n- https://app.joovoice.com/mcp/tools.json\ndocs: https://joovoice.com/api#tools\nnote: Scope names come from the OAuth metadata. The provider publishes no scope descriptions; tools lists the published tool\n  schemas that name each scope.\nscopes:\n- name: account:read\n  tools:\n  - check_account\n- name: account:settings\n  tools: []\n- name: tasks:read\n  tools:\n  - prepare_task\n  - revise_task\n  - answer_questions\n  - refresh_quote\n  - approve_call\n  - list_tasks\n  - find_task\n  - get_task\n  - wait_for_task\n  - close_task\n  - end_call\n  - get_guide\n- name: tasks:prepare\n  tools:\n  - prepare_task\n  - revise_task\n  - refresh_quote\n  - approve_call\n  - close_task\n- name: tasks:answer\n  tools:\n  - answer_questions\n- name: calls:end\n  tools:\n  - end_call\n- name: tasks:approve\n\
  \  tools:\n  - approve_call\n"
source_yaml_url: https://artifacts.apis.io/joovoice-com/scopes/joovoice-com-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Artificial Intelligence
- Voice
- Phone Calls
- Automation
- AI Agents
- MCP
token_bound: false
token_urls: []
---
