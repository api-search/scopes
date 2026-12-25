---
api_specs:
- filename: loopfour-agents-api-openapi.yml
  format: yaml
  label: Loopfour Agents API
  slug: loopfour-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-agents-api-openapi.yml
- filename: loopfour-blocks-api-openapi.yml
  format: yaml
  label: Loopfour Blocks API
  slug: loopfour-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-blocks-api-openapi.yml
- filename: loopfour-connections-api-openapi.yml
  format: yaml
  label: Loopfour Connections API
  slug: loopfour-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-connections-api-openapi.yml
- filename: loopfour-runs-api-openapi.yml
  format: yaml
  label: Loopfour Runs API
  slug: loopfour-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-runs-api-openapi.yml
- filename: loopfour-secrets-api-openapi.yml
  format: yaml
  label: Loopfour Secrets API
  slug: loopfour-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-secrets-api-openapi.yml
- filename: loopfour-tables-api-openapi.yml
  format: yaml
  label: Loopfour Tables API
  slug: loopfour-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-tables-api-openapi.yml
- filename: loopfour-webhooks-api-openapi.yml
  format: yaml
  label: Loopfour Webhooks API
  slug: loopfour-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-webhooks-api-openapi.yml
- filename: loopfour-workflows-api-openapi.yml
  format: yaml
  label: Loopfour Workflows API
  slug: loopfour-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-workflows-api-openapi.yml
authorization_urls: []
description: ''
docs: https://loopfour.ai/docs/developers/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Loopfour Scopes
name_suffix: OAuth Scopes
note: 'Scopes are carried by API keys (x-api-key) and by MCP OAuth sign-ins; the OpenAPI declares only an apiKey scheme, so these are documented, not spec-declared. Legacy-scope equivalence: workflows:read passes for runs:read, tables:read, files:read, dashboards:read and audit:read; workflows:write passes for tables:write, files:write, dashboards:write and approvals:decide; connections:write passes for connections:connect and connections:channels.'
oauth_evidence: true
overview: 'Loopfour publishes 20 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Loopfour API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Loopfour
provider_slug: loopfour
schemes: []
scope_count: 20
scope_names:
- workflows:read
- workflows:write
- workflows:execute
- runs:read
- runs:write
- connections:read
- connections:write
- connections:connect
- connections:channels
- secrets:read
- secrets:write
- webhooks:manage
- tables:read
- tables:write
- files:read
- files:write
- dashboards:read
- dashboards:write
- approvals:decide
- audit:read
scopes:
- description: List and read workflows, versions and schedules; validate a workflow file. Also accepted on run, table, file, dashboard and audit-log reads
  flows: []
  scope: workflows:read
- description: Create, update, activate, pause, archive and roll back workflows. Also accepted on table, file, dashboard and approval writes
  flows: []
  scope: workflows:write
- description: Start a run, start a scheduled run now, and cancel, retry or restart a run
  flows: []
  scope: workflows:execute
- description: Read runs and run logs
  flows: []
  scope: runs:read
- description: Defined, but no endpoint checks it today
  flows: []
  scope: runs:write
- description: List and read connections
  flows: []
  scope: connections:read
- description: Create, update and remove connections
  flows: []
  scope: connections:write
- description: Start a new connection through a Studio connect link, nothing more
  flows: []
  scope: connections:connect
- description: Select and remove the Slack channels a company can use, and make a Slack channel code. Needs a signed-in owner or admin; an API key gets 403
  flows: []
  scope: connections:channels
- description: List a workflow's secrets (values are masked)
  flows: []
  scope: secrets:read
- description: Create, rotate and delete workflow secrets
  flows: []
  scope: secrets:write
- description: Manage the endpoints Loopfour sends run events to
  flows: []
  scope: webhooks:manage
- description: Read data tables
  flows: []
  scope: tables:read
- description: Change data tables
  flows: []
  scope: tables:write
- description: Read workspace files
  flows: []
  scope: files:read
- description: Change workspace files
  flows: []
  scope: files:write
- description: Read dashboards and widgets
  flows: []
  scope: dashboards:read
- description: Change dashboards and widgets
  flows: []
  scope: dashboards:write
- description: Approve or reject a pending approval
  flows: []
  scope: approvals:decide
- description: Read the audit log
  flows: []
  scope: audit:read
slug: loopfour-scopes
source_filename: loopfour-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://loopfour.ai/docs/developers/authentication#scopes\ndocs: https://loopfour.ai/docs/developers/authentication\nnote: >-\n  Scopes are carried by API keys (x-api-key) and by MCP OAuth sign-ins; the OpenAPI declares only an\n  apiKey scheme, so these are documented, not spec-declared. Legacy-scope equivalence: workflows:read\n  passes for runs:read, tables:read, files:read, dashboards:read and audit:read; workflows:write passes\n  for tables:write, files:write, dashboards:write and approvals:decide; connections:write passes for\n  connections:connect and connections:channels.\nscopes:\n- {name: 'workflows:read', description: 'List and read workflows, versions and schedules; validate a workflow file. Also accepted on run, table, file, dashboard and audit-log reads'}\n- {name: 'workflows:write', description: 'Create, update, activate, pause, archive and roll back workflows. Also accepted on table, file, dashboard and approval\
  \ writes'}\n- {name: 'workflows:execute', description: 'Start a run, start a scheduled run now, and cancel, retry or restart a run'}\n- {name: 'runs:read', description: 'Read runs and run logs'}\n- {name: 'runs:write', description: 'Defined, but no endpoint checks it today'}\n- {name: 'connections:read', description: 'List and read connections'}\n- {name: 'connections:write', description: 'Create, update and remove connections'}\n- {name: 'connections:connect', description: 'Start a new connection through a Studio connect link, nothing more'}\n- {name: 'connections:channels', description: 'Select and remove the Slack channels a company can use, and make a Slack channel code. Needs a signed-in owner or admin; an API key gets 403'}\n- {name: 'secrets:read', description: \"List a workflow's secrets (values are masked)\"}\n- {name: 'secrets:write', description: 'Create, rotate and delete workflow secrets'}\n- {name: 'webhooks:manage', description: 'Manage the endpoints Loopfour sends run events\
  \ to'}\n- {name: 'tables:read', description: 'Read data tables'}\n- {name: 'tables:write', description: 'Change data tables'}\n- {name: 'files:read', description: 'Read workspace files'}\n- {name: 'files:write', description: 'Change workspace files'}\n- {name: 'dashboards:read', description: 'Read dashboards and widgets'}\n- {name: 'dashboards:write', description: 'Change dashboards and widgets'}\n- {name: 'approvals:decide', description: 'Approve or reject a pending approval'}\n- {name: 'audit:read', description: 'Read the audit log'}\n"
source_yaml_url: https://artifacts.apis.io/loopfour/scopes/loopfour-scopes.yml
summary_line: 20 scopes
tags:
- Company
- Finance Automation
- AI Agents
- Accounts Receivable
- Revenue Recognition
- Financial Close
- ERP Integration
- MCP
token_bound: false
token_urls: []
---
