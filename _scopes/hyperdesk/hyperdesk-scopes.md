---
api_specs:
- filename: hyperdesk-openapi-generated.yml
  format: yaml
  label: Hyperdesk API
  slug: hyperdesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdesk/openapi/_ae-authored/hyperdesk-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://hyperdesk.com/docs/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hyperdesk Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Hyperdesk publishes 41 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hyperdesk API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hyperdesk
provider_slug: hyperdesk
schemes: []
scope_count: 41
scope_names:
- candidates.read
- candidates.write
- candidates.delete
- applications.read
- applications.write
- applications.delete
- jobs.read
- jobs.write
- jobs.delete
- interviews.read
- interviews.write
- interviews.delete
- offers.read
- offers.write
- offers.delete
- communication.read
- communication.write
- communication.delete
- sourcing.read
- sourcing.write
- sourcing.delete
- reports.read
- reports.write
- reports.delete
- tasks.read
- tasks.write
- tasks.delete
- admin.read
- admin.write
- admin.delete
- people.read
- people.write
- people.delete
- ai.read
- ai.write
- ai.delete
- integrations.read
- integrations.write
- integrations.delete
- profile
- email
scopes:
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: candidates.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: candidates.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: candidates.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: applications.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: applications.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: applications.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: jobs.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: jobs.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: jobs.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: interviews.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: interviews.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: interviews.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: offers.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: offers.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: offers.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: communication.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: communication.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: communication.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: sourcing.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: sourcing.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: sourcing.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: reports.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: reports.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: reports.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: tasks.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: tasks.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: tasks.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: admin.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: admin.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: admin.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: people.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: people.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: people.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: ai.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: ai.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: ai.delete
- description: Use the area's reads (search, list, info, reports)
  flows: []
  scope: integrations.read
- description: Use the area's writes, including the ones marked destructive
  flows: []
  scope: integrations.write
- description: Use only the area's destructive writes (such as merging or erasing)
  flows: []
  scope: integrations.delete
- description: OAuth scope advertised by the MCP protected-resource metadata
  flows: []
  scope: profile
- description: OAuth scope advertised by the MCP protected-resource metadata
  flows: []
  scope: email
slug: hyperdesk-scopes
source_filename: hyperdesk-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Hyperdesk scopes\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://hyperdesk.com/docs/api#scopes\ndocs: https://hyperdesk.com/docs/api\nformat: 'API key scopes are a JSON object by area, each with read, write or delete, e.g. { \"candidates\": { \"read\": true } }'\naliases:\n  analytics: reports\n  openings: jobs\n  auditLog: admin\nunscoped: Discovery (whoami, capability.search, capability.describe) and undo need no scope.\nscopes:\n- name: candidates.read\n  area: candidates\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: candidates.write\n  area: candidates\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: candidates.delete\n  area: candidates\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: applications.read\n  area: applications\n\
  \  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: applications.write\n  area: applications\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: applications.delete\n  area: applications\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: jobs.read\n  area: jobs\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: jobs.write\n  area: jobs\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: jobs.delete\n  area: jobs\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: interviews.read\n  area: interviews\n  permission: read\n  description:\
  \ Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: interviews.write\n  area: interviews\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: interviews.delete\n  area: interviews\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: offers.read\n  area: offers\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: offers.write\n  area: offers\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: offers.delete\n  area: offers\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: communication.read\n  area: communication\n  permission: read\n  description: Use the area's reads\
  \ (search, list, info, reports)\n  kind: api-key-scope\n- name: communication.write\n  area: communication\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: communication.delete\n  area: communication\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: sourcing.read\n  area: sourcing\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: sourcing.write\n  area: sourcing\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: sourcing.delete\n  area: sourcing\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: reports.read\n  area: reports\n  permission: read\n  description: Use the area's reads (search,\
  \ list, info, reports)\n  kind: api-key-scope\n- name: reports.write\n  area: reports\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: reports.delete\n  area: reports\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: tasks.read\n  area: tasks\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: tasks.write\n  area: tasks\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: tasks.delete\n  area: tasks\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: admin.read\n  area: admin\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: admin.write\n\
  \  area: admin\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: admin.delete\n  area: admin\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: people.read\n  area: people\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: people.write\n  area: people\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: people.delete\n  area: people\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: ai.read\n  area: ai\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: ai.write\n  area: ai\n  permission: write\n  description: Use the area's writes,\
  \ including the ones marked destructive\n  kind: api-key-scope\n- name: ai.delete\n  area: ai\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: integrations.read\n  area: integrations\n  permission: read\n  description: Use the area's reads (search, list, info, reports)\n  kind: api-key-scope\n- name: integrations.write\n  area: integrations\n  permission: write\n  description: Use the area's writes, including the ones marked destructive\n  kind: api-key-scope\n- name: integrations.delete\n  area: integrations\n  permission: delete\n  description: Use only the area's destructive writes (such as merging or erasing)\n  kind: api-key-scope\n- name: profile\n  description: OAuth scope advertised by the MCP protected-resource metadata\n  kind: oauth\n- name: email\n  description: OAuth scope advertised by the MCP protected-resource metadata\n  kind: oauth\n"
source_yaml_url: https://artifacts.apis.io/hyperdesk/scopes/hyperdesk-scopes.yml
summary_line: 41 scopes
tags:
- Applicant Tracking
- Recruiting
- Hiring
- Human Resources
- AI Agents
- MCP
- Webhook
- Company
token_bound: false
token_urls: []
---
