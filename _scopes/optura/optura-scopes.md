---
api_specs:
- filename: optura-openapi-generated.yml
  format: yaml
  label: Optura Platform API
  slug: optura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optura/openapi/_ae-authored/optura-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.optura.ai/settings/service-accounts
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Optura Scopes
name_suffix: OAuth Scopes
note: Scopes are granted per service account; only the scopes the account's role (Audit or COE) allows are offered.
oauth_evidence: true
overview: 'Optura publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Optura API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Optura
provider_slug: optura
schemes: []
scope_count: 9
scope_names:
- use-cases.read
- use-cases.write
- attachments.read
- attachments.write
- approvals.read
- tasks.read
- tasks.write
- executions.read
- executions.write
scopes:
- description: List and read use cases
  flows: []
  scope: use-cases.read
- description: Update use cases' data points
  flows: []
  scope: use-cases.write
- description: Read use cases' attachments
  flows: []
  scope: attachments.read
- description: Attach documents to use cases
  flows: []
  scope: attachments.write
- description: Read use cases' approvals
  flows: []
  scope: approvals.read
- description: List tasks
  flows: []
  scope: tasks.read
- description: Create tasks and their API keys
  flows: []
  scope: tasks.write
- description: Read tasks' executions
  flows: []
  scope: executions.read
- description: Record executions
  flows: []
  scope: executions.write
slug: optura-scopes
source_filename: optura-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-23''

  method: searched

  source: https://docs.optura.ai/settings/service-accounts

  docs: https://docs.optura.ai/settings/service-accounts

  note: Scopes are granted per service account; only the scopes the account''s role (Audit or COE) allows are offered.

  scopes:

  - {name: use-cases.read, description: List and read use cases, roles: [Audit, COE]}

  - {name: use-cases.write, description: "Update use cases'' data points", roles: [COE]}

  - {name: attachments.read, description: "Read use cases'' attachments", roles: [Audit, COE]}

  - {name: attachments.write, description: Attach documents to use cases, roles: [COE]}

  - {name: approvals.read, description: "Read use cases'' approvals", roles: [Audit, COE]}

  - {name: tasks.read, description: List tasks, roles: [COE]}

  - {name: tasks.write, description: Create tasks and their API keys, roles: [COE]}

  - {name: executions.read, description: "Read tasks'' executions", roles: [COE]}

  - {name: executions.write, description: Record executions, roles: [COE]}

  '
source_yaml_url: https://artifacts.apis.io/optura/scopes/optura-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Healthcare
- Artificial Intelligence
- AI Governance
- ROI Measurement
- Enterprise Software
- Self-Hosted
token_bound: false
token_urls: []
---
