---
api_specs:
- filename: gushwork-openapi-generated.yml
  format: yaml
  label: Gushwork API
  slug: gushwork-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gushwork/openapi/_ae-authored/gushwork-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://relay-docs.gushwork.org/admin-api/credentials-and-roles/#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Gushwork Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Gushwork publishes 16 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gushwork API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gushwork
provider_slug: gushwork
schemes: []
scope_count: 16
scope_names:
- config:read
- prompts:read
- calls:read
- calls:bodies
- access:read
- repairs:read
- prompts:write
- configs:write
- providers:write
- settings:write
- allowlist:write
- caller-keys:write
- llm:spend
- feedback:write
- repairs:write
- organization
scopes:
- description: Providers (credentials masked), configs and their versions, guardrails, settings, health, models, pricing proposals and probes, the pricing check and the cost check list
  flows: []
  scope: config:read
- description: Prompts, partials, folders and labels; render a prompt
  flows: []
  scope: prompts:read
- description: The MCP call, trace and analytics tools, and GET /admin/prompt-cache/advice; not bodies or prompt variables
  flows: []
  scope: calls:read
- description: 'Request and response bodies and prompt variables: MCP get_call_body, variables in get_call, and exports'
  flows: []
  scope: calls:bodies
- description: Members, invitations, caller keys, the admin key list and the audit trail
  flows: []
  scope: access:read
- description: Repair runs, their shards and the calls they changed, and the preview of a run
  flows: []
  scope: repairs:read
- description: Create, edit, version, label, move, file and delete prompts, partials and folders
  flows: []
  scope: prompts:write
- description: Create, edit and delete configs and guardrails; restore a config version
  flows: []
  scope: configs:write
- description: Create, edit, delete, duplicate and import providers; refresh a provider's models and set their types
  flows: []
  scope: providers:write
- description: 'Workspace settings except the allowlist: retry, health, recording, limits, extraStripHeaders and the pricing agent'
  flows: []
  scope: settings:write
- description: The workspace's allowlist; full access to stored credentials when combined with configs:write, providers:write or llm:spend
  flows: []
  scope: allowlist:write
- description: Create API keys (caller keys)
  flows: []
  scope: caller-keys:write
- description: 'Routes that call a provider with its stored credential: POST /admin/test, prompt run, pricing propose, cost check discover, test and run'
  flows: []
  scope: llm:spend
- description: POST /admin/calls/{key}/feedback
  flows: []
  scope: feedback:write
- description: Start, pause, resume, cancel and continue repairs; includes repairs:read
  flows: []
  scope: repairs:write
- description: Every route that needs an organization admin, while the key's owner is one; granted only by an organization admin
  flows: []
  scope: organization
slug: gushwork-scopes
source_filename: gushwork-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://relay-docs.gushwork.org/admin-api/credentials-and-roles/\ndocs: https://relay-docs.gushwork.org/admin-api/credentials-and-roles/#scopes\nmechanism: 'Scopes on Relay admin API keys (not OAuth). Fixed at key creation; a key made without scopes (scopes:\n  null) does everything its owner''s role allows except create admin keys. Missing scope -> 403 {\"error\": \"This\n  admin key does not have the \\\"<scope>\\\" scope.\", \"scope\": \"<scope>\"}.'\nscopes:\n- name: config:read\n  group: read\n  description: Providers (credentials masked), configs and their versions, guardrails, settings, health, models,\n    pricing proposals and probes, the pricing check and the cost check list\n- name: prompts:read\n  group: read\n  description: Prompts, partials, folders and labels; render a prompt\n- name: calls:read\n  group: read\n  description: The MCP call, trace and analytics tools, and GET /admin/prompt-cache/advice; not bodies\
  \ or prompt\n    variables\n- name: calls:bodies\n  group: read\n  description: 'Request and response bodies and prompt variables: MCP get_call_body, variables in get_call, and\n    exports'\n- name: access:read\n  group: read\n  description: Members, invitations, caller keys, the admin key list and the audit trail\n- name: repairs:read\n  group: read\n  description: Repair runs, their shards and the calls they changed, and the preview of a run\n- name: prompts:write\n  group: write\n  description: Create, edit, version, label, move, file and delete prompts, partials and folders\n- name: configs:write\n  group: write\n  description: Create, edit and delete configs and guardrails; restore a config version\n- name: providers:write\n  group: write\n  description: Create, edit, delete, duplicate and import providers; refresh a provider's models and set their types\n- name: settings:write\n  group: write\n  description: 'Workspace settings except the allowlist: retry, health, recording, limits,\
  \ extraStripHeaders and\n    the pricing agent'\n- name: allowlist:write\n  group: write\n  description: The workspace's allowlist; full access to stored credentials when combined with configs:write, providers:write\n    or llm:spend\n- name: caller-keys:write\n  group: write\n  description: Create API keys (caller keys)\n- name: llm:spend\n  group: write\n  description: 'Routes that call a provider with its stored credential: POST /admin/test, prompt run, pricing propose,\n    cost check discover, test and run'\n- name: feedback:write\n  group: write\n  description: POST /admin/calls/{key}/feedback\n- name: repairs:write\n  group: write\n  description: Start, pause, resume, cancel and continue repairs; includes repairs:read\n- name: organization\n  group: organization\n  description: Every route that needs an organization admin, while the key's owner is one; granted only by an organization\n    admin\n"
source_yaml_url: https://artifacts.apis.io/gushwork/scopes/gushwork-scopes.yml
summary_line: 16 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Lead Generation
- Marketing
- Sales Automation
- Invoicing
- Accounts Receivable
- Small Business
token_bound: false
token_urls: []
---
