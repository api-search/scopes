---
api_specs:
- filename: heaven-dev-project-api-openapi.yml
  format: yaml
  label: Heaven Project API
  slug: heaven-dev-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-project-api-openapi.yml
- filename: heaven-dev-runs-api-openapi.yml
  format: yaml
  label: Heaven Runs API
  slug: heaven-dev-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-runs-api-openapi.yml
- filename: heaven-dev-sandbox-templates-api-openapi.yml
  format: yaml
  label: Heaven Sandbox Templates API
  slug: heaven-dev-sandbox-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-sandbox-templates-api-openapi.yml
- filename: heaven-dev-sandboxes-api-openapi.yml
  format: yaml
  label: Heaven Sandboxes API
  slug: heaven-dev-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-sandboxes-api-openapi.yml
- filename: heaven-dev-snapshots-api-openapi.yml
  format: yaml
  label: Heaven Snapshots API
  slug: heaven-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-snapshots-api-openapi.yml
authorization_urls: []
description: ''
docs: https://heaven.dev/docs/keys#actions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Heaven Scopes
name_suffix: OAuth Scopes
note: Project-key actions (permissions). The REST API uses bearer project keys, not OAuth scopes; MCP OAuth approvals grant Full access or Read-only, which map onto these action sets. Each OpenAPI operation names its required actions in x-heaven.permissions.
oauth_evidence: true
overview: 'Heaven publishes 21 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Heaven API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Heaven
provider_slug: heaven-dev
schemes: []
scope_count: 21
scope_names:
- status
- create
- start
- stop
- pause
- resume
- idle
- cancel
- delete
- fork
- exec
- result
- logs
- files
- terminal
- ssh
- storage
- preview
- publish
- withdraw
- wallet
scopes:
- description: List sandboxes and read their state. Most tasks also need it to wait for the result
  flows: []
  scope: status
- description: Create sandboxes
  flows: []
  scope: create
- description: Start, stop, pause and resume sandboxes
  flows: []
  scope: start
- description: Start, stop, pause and resume sandboxes
  flows: []
  scope: stop
- description: Start, stop, pause and resume sandboxes
  flows: []
  scope: pause
- description: Start, stop, pause and resume sandboxes
  flows: []
  scope: resume
- description: Change a sandbox's labels and when it pauses or stops by itself
  flows: []
  scope: idle
- description: Cancel a queued start
  flows: []
  scope: cancel
- description: Delete sandboxes
  flows: []
  scope: delete
- description: Fork stopped sandboxes and create snapshots
  flows: []
  scope: fork
- description: Run commands and cancel them
  flows: []
  scope: exec
- description: Read command output. `logs` also lists a sandbox's commands
  flows: []
  scope: result
- description: Read command output. `logs` also lists a sandbox's commands
  flows: []
  scope: logs
- description: Upload, download and change files
  flows: []
  scope: files
- description: Open a shell
  flows: []
  scope: terminal
- description: Open a shell
  flows: []
  scope: ssh
- description: See the size of a save
  flows: []
  scope: storage
- description: Open and list private previews
  flows: []
  scope: preview
- description: Share or publish a preview, and close one. Owners only
  flows: []
  scope: publish
- description: Share or publish a preview, and close one. Owners only
  flows: []
  scope: withdraw
- description: Read the project's balance. Owners only
  flows: []
  scope: wallet
slug: heaven-dev-scopes
source_filename: heaven-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://heaven.dev/docs/keys\ndocs: https://heaven.dev/docs/keys#actions\nname: Heaven permissions\nnote: Project-key actions (permissions). The REST API uses bearer project keys, not OAuth scopes; MCP OAuth approvals grant Full access or Read-only, which map onto these action sets. Each OpenAPI operation\n  names its required actions in x-heaven.permissions.\nlevels:\n- name: Full access\n  description: Every sandbox action your role allows in the project\n- name: Read-only\n  description: List sandboxes and commands, read their state and read command output. It can't change anything or read files\nscopes:\n- name: status\n  description: List sandboxes and read their state. Most tasks also need it to wait for the result\n- name: create\n  description: Create sandboxes\n- name: start\n  description: Start, stop, pause and resume sandboxes\n- name: stop\n  description: Start, stop, pause and resume sandboxes\n- name: pause\n\
  \  description: Start, stop, pause and resume sandboxes\n- name: resume\n  description: Start, stop, pause and resume sandboxes\n- name: idle\n  description: Change a sandbox's labels and when it pauses or stops by itself\n- name: cancel\n  description: Cancel a queued start\n- name: delete\n  description: Delete sandboxes\n- name: fork\n  description: Fork stopped sandboxes and create snapshots\n- name: exec\n  description: Run commands and cancel them\n- name: result\n  description: Read command output. `logs` also lists a sandbox's commands\n- name: logs\n  description: Read command output. `logs` also lists a sandbox's commands\n- name: files\n  description: Upload, download and change files\n- name: terminal\n  description: Open a shell\n- name: ssh\n  description: Open a shell\n- name: storage\n  description: See the size of a save\n- name: preview\n  description: Open and list private previews\n- name: publish\n  description: Share or publish a preview, and close one. Owners only\n\
  - name: withdraw\n  description: Share or publish a preview, and close one. Owners only\n- name: wallet\n  description: Read the project's balance. Owners only\n"
source_yaml_url: https://artifacts.apis.io/heaven-dev/scopes/heaven-dev-scopes.yml
summary_line: 21 scopes
tags:
- Sandbox
- Virtual Machines
- AI Agents
- Code Execution
- MCP
- Developer Tools
- CI/CD
- Cloud Infrastructure
token_bound: false
token_urls: []
---
