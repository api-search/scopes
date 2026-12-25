---
api_specs:
- filename: skillhook-dev-account-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Account API
  slug: skillhook-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-account-api-openapi.yml
- filename: skillhook-dev-billing-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Billing API
  slug: skillhook-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-billing-api-openapi.yml
- filename: skillhook-dev-deliveries-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Deliveries API
  slug: skillhook-dev-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-deliveries-api-openapi.yml
- filename: skillhook-dev-feedback-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Feedback API
  slug: skillhook-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-feedback-api-openapi.yml
- filename: skillhook-dev-jobs-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Jobs API
  slug: skillhook-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-jobs-api-openapi.yml
- filename: skillhook-dev-machines-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Machines API
  slug: skillhook-dev-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-machines-api-openapi.yml
- filename: skillhook-dev-skills-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Skills API
  slug: skillhook-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-skills-api-openapi.yml
- filename: skillhook-dev-support-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Support API
  slug: skillhook-dev-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-support-api-openapi.yml
- filename: skillhook-dev-tools-api-openapi.yml
  format: yaml
  label: Skillhook Cloud Tools API
  slug: skillhook-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillhook-dev/openapi/skillhook-dev-tools-api-openapi.yml
authorization_urls: []
description: ''
docs: https://skillhook.dev/docs/keys
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Skillhook Cloud Scopes
name_suffix: OAuth Scopes
note: These scopes are carried by organisation API keys (bearerAuth); openapi.json declares no oauth2 scheme. A key has exactly one scope, and each maps onto an organisation role. MCP connectors signed in through OAuth act with the tools the approving person's role allows.
oauth_evidence: true
overview: 'Skillhook Cloud publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Skillhook Cloud API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Skillhook Cloud
provider_slug: skillhook-dev
schemes: []
scope_count: 3
scope_names:
- fleet:read
- fleet:run
- fleet:admin
scopes:
- description: The overview, stats, alerts, machines, skills, jobs, deliveries, hosted URLs (on or off, never the URL), commands, settings, members, problem reports.
  flows: []
  scope: fleet:read
- description: Also skill sources, job files, live output and the hosted URLs themselves; run and test skills, answer agents, replay, cancel, dismiss alerts.
  flows: []
  scope: fleet:run
- description: Also the audit log and notification channels; save and delete skills, hosted URLs on and off, rename and disconnect machines, settings, configuration changes, restarts, updates, secrets.
  flows: []
  scope: fleet:admin
slug: skillhook-dev-scopes
source_filename: skillhook-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://skillhook.dev/docs/keys.md\ndocs: https://skillhook.dev/docs/keys\nnote: These scopes are carried by organisation API keys (bearerAuth); openapi.json declares no oauth2 scheme. A key has exactly one scope, and each maps onto an organisation role. MCP connectors signed in through OAuth act with the tools the approving person's role allows.\nscopes:\n- name: fleet:read\n  acts_as: viewer\n  description: The overview, stats, alerts, machines, skills, jobs, deliveries, hosted URLs (on or off, never the URL), commands, settings, members, problem reports.\n- name: fleet:run\n  acts_as: member\n  description: Also skill sources, job files, live output and the hosted URLs themselves; run and test skills, answer agents, replay, cancel, dismiss alerts.\n- name: fleet:admin\n  acts_as: admin\n  description: Also the audit log and notification channels; save and delete skills, hosted URLs on and off, rename and disconnect machines,\
  \ settings, configuration changes, restarts, updates, secrets.\nnever_granted:\n- Managing keys, inviting or removing people, changing roles and adding notification channels require the dashboard; no scope acts as owner.\n"
source_yaml_url: https://artifacts.apis.io/skillhook-dev/scopes/skillhook-dev-scopes.yml
summary_line: 3 scopes
tags:
- Company
- AI Agents
- Webhooks
- Agent Skills
- Claude Code
- Codex
- Automation
- MCP
token_bound: false
token_urls: []
---
