---
authorization_urls: []
description: ''
docs: https://perfolio.io/platform/agents
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Perfolio Scopes
name_suffix: OAuth Scopes
note: Scopes on Perfolio MCP tokens (not OAuth 2.0); each MCP tool declares a requiredScope.
oauth_evidence: true
overview: 'Perfolio publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Perfolio API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Perfolio
provider_slug: perfolio-io
schemes: []
scope_count: 5
scope_names:
- read:coverage
- read:evidence
- capture:write
- read:plan
- plan:write
scopes:
- description: Read ladder gaps and rubric coverage
  flows: []
  scope: read:coverage
- description: Read accepted evidence, open loops and recent captures
  flows: []
  scope: read:evidence
- description: Send drafts to the user Inbox
  flows: []
  scope: capture:write
- description: Read Focus tasks and opportunities
  flows: []
  scope: read:plan
- description: Change the plan (Focus, follow-ups, saved opportunities) only when the user asks; undoable
  flows: []
  scope: plan:write
slug: perfolio-io-scopes
source_filename: perfolio-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Perfolio token scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://perfolio.io/llms.txt\ndocs: https://perfolio.io/platform/agents\nnote: Scopes on Perfolio MCP tokens (not OAuth 2.0); each MCP tool declares a requiredScope.\nscopes:\n- name: read:coverage\n  description: Read ladder gaps and rubric coverage\n  tools:\n  - perfolio_get_gaps\n  - perfolio_get_coverage\n- name: read:evidence\n  description: Read accepted evidence, open loops and recent captures\n  tools:\n  - perfolio_get_evidence\n  - perfolio_get_open_loops\n  - perfolio_get_last_capture\n- name: capture:write\n  description: Send drafts to the user Inbox\n  tools:\n  - perfolio_start_session\n  - perfolio_record_work\n  - perfolio_end_session\n  - perfolio_capture\n- name: read:plan\n  description: Read Focus tasks and opportunities\n  tools:\n  - perfolio_get_focus\n  - perfolio_get_opportunities\n- name: plan:write\n  description: Change the plan (Focus, follow-ups, saved opportunities)\
  \ only when the user asks; undoable\n  tools:\n  - perfolio_add_focus_task\n  - perfolio_add_follow_up\n  - perfolio_save_opportunity\n  - perfolio_undo\n"
source_yaml_url: https://artifacts.apis.io/perfolio-io/scopes/perfolio-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Career Development
- Performance Reviews
- Engineering Productivity
- MCP
- AI Agents
- CLI
token_bound: false
token_urls: []
---
