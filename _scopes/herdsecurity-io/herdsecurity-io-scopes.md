---
api_specs:
- filename: herdsecurity-io-audit-logs-api-openapi.yml
  format: yaml
  label: Herd Security Audit Logs API
  slug: herdsecurity-io-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-audit-logs-api-openapi.yml
- filename: herdsecurity-io-enrollments-api-openapi.yml
  format: yaml
  label: Herd Security Enrollments API
  slug: herdsecurity-io-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-enrollments-api-openapi.yml
- filename: herdsecurity-io-groups-api-openapi.yml
  format: yaml
  label: Herd Security Groups API
  slug: herdsecurity-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-groups-api-openapi.yml
- filename: herdsecurity-io-integration-evidence-api-openapi.yml
  format: yaml
  label: Herd Security Integration / Evidence API
  slug: herdsecurity-io-integration-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-integration-evidence-api-openapi.yml
- filename: herdsecurity-io-phishing-api-openapi.yml
  format: yaml
  label: Herd Security Phishing API
  slug: herdsecurity-io-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-phishing-api-openapi.yml
- filename: herdsecurity-io-points-api-openapi.yml
  format: yaml
  label: Herd Security Points API
  slug: herdsecurity-io-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-points-api-openapi.yml
- filename: herdsecurity-io-tags-api-openapi.yml
  format: yaml
  label: Herd Security Tags API
  slug: herdsecurity-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-tags-api-openapi.yml
- filename: herdsecurity-io-tracks-api-openapi.yml
  format: yaml
  label: Herd Security Tracks API
  slug: herdsecurity-io-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-tracks-api-openapi.yml
- filename: herdsecurity-io-trainings-api-openapi.yml
  format: yaml
  label: Herd Security Trainings API
  slug: herdsecurity-io-trainings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-trainings-api-openapi.yml
- filename: herdsecurity-io-users-api-openapi.yml
  format: yaml
  label: Herd Security Users API
  slug: herdsecurity-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herdsecurity-io/openapi/herdsecurity-io-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://herd-security.gitbook.io/herd-security-docs/api-documentation/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Herd Security Scopes
name_suffix: OAuth Scopes
note: A client that asks for no scopes gets herd:read and herd:training:draft.
oauth_evidence: true
overview: 'Herd Security publishes 21 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Herd Security API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Herd Security
provider_slug: herdsecurity-io
schemes: []
scope_count: 21
scope_names:
- content.read
- users.read
- enrollments.read
- compliance.read
- policies.read
- audit.read
- points.read
- risk.read
- groups.read
- phishing.read
- herd:read
- herd:training:draft
- herd:ai_insights:read
- herd:ai_insights:setup
- herd:ai_insights:govern
- herd:people:leave
- herd:risk:people
- herd:training:publish
- herd:training:nudge
- herd:training:assign
- herd:campaign:run
scopes:
- description: Trainings, tracks and tags
  flows: []
  scope: content.read
- description: Users
  flows: []
  scope: users.read
- description: Enrollments
  flows: []
  scope: enrollments.read
- description: Compliance frameworks
  flows: []
  scope: compliance.read
- description: Policy attestations
  flows: []
  scope: policies.read
- description: Audit logs
  flows: []
  scope: audit.read
- description: Points (weekly, monthly, all time)
  flows: []
  scope: points.read
- description: Risk score and training status of one person
  flows: []
  scope: risk.read
- description: Groups and their members
  flows: []
  scope: groups.read
- description: Phishing campaigns and recipient results
  flows: []
  scope: phishing.read
- description: Read your organization's training, compliance, policy and simulation reporting, including named people
  flows: []
  scope: herd:read
- description: Create and edit draft trainings
  flows: []
  scope: herd:training:draft
- description: Read your organization's AI Insights totals and counts
  flows: []
  scope: herd:ai_insights:read
- description: Read the Cursor setup steps from AI Insights → Setup
  flows: []
  scope: herd:ai_insights:setup
- description: Read AI agents, runs and rules; set an agent's owner; draft a rule; change a rule's mode; shut an agent down
  flows: []
  scope: herd:ai_insights:govern
- description: Set or end a leave for a person in your organization
  flows: []
  scope: herd:people:leave
- description: Read named people's risk
  flows: []
  scope: herd:risk:people
- description: Add training drafts this connection created to your library, and create tracks from library trainings
  flows: []
  scope: herd:training:publish
- description: Send a reminder to people who have not finished a training or track
  flows: []
  scope: herd:training:nudge
- description: Assign trainings and tracks to people and groups
  flows: []
  scope: herd:training:assign
- description: Create, schedule, launch, pause and resume email phishing simulation campaigns
  flows: []
  scope: herd:campaign:run
slug: herdsecurity-io-scopes
source_filename: herdsecurity-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://herd-security.gitbook.io/herd-security-docs/api-documentation/authentication\n- https://herd-security.gitbook.io/herd-security-docs/api-documentation/mcp-server\n- https://api.herdsecurity.io/.well-known/oauth-protected-resource\ndocs: https://herd-security.gitbook.io/herd-security-docs/api-documentation/authentication\nscopes:\n- name: content.read\n  surface: rest-api-key\n  endpoints:\n  - /tags\n  - /tags/{tag_id}/trainings\n  - /trainings\n  - /tracks\n  description: Trainings, tracks and tags\n- name: users.read\n  surface: rest-api-key\n  endpoints:\n  - /users\n  description: Users\n- name: enrollments.read\n  surface: rest-api-key\n  endpoints:\n  - /enrollments\n  description: Enrollments\n- name: compliance.read\n  surface: rest-api-key\n  endpoints:\n  - /integration/frameworks\n  - /integration/frameworks/{framework}/completions\n  description: Compliance frameworks\n- name: policies.read\n  surface:\
  \ rest-api-key\n  endpoints:\n  - /integration/policy-attestations\n  description: Policy attestations\n- name: audit.read\n  surface: rest-api-key\n  endpoints:\n  - /audit-logs\n  description: Audit logs\n- name: points.read\n  surface: rest-api-key\n  endpoints:\n  - /points\n  description: Points (weekly, monthly, all time)\n- name: risk.read\n  surface: rest-api-key\n  endpoints:\n  - /users/lookup\n  description: Risk score and training status of one person\n- name: groups.read\n  surface: rest-api-key\n  endpoints:\n  - /groups\n  - /groups/{group_id}/members\n  description: Groups and their members\n- name: phishing.read\n  surface: rest-api-key\n  endpoints:\n  - /phishing/campaigns\n  - /phishing/campaigns/{campaign_id}/recipients\n  description: Phishing campaigns and recipient results\n- name: herd:read\n  surface: mcp-oauth\n  description: Read your organization's training, compliance, policy and simulation reporting, including named people\n- name: herd:training:draft\n \
  \ surface: mcp-oauth\n  description: Create and edit draft trainings\n- name: herd:ai_insights:read\n  surface: mcp-oauth\n  description: Read your organization's AI Insights totals and counts\n- name: herd:ai_insights:setup\n  surface: mcp-oauth\n  description: Read the Cursor setup steps from AI Insights → Setup\n- name: herd:ai_insights:govern\n  surface: mcp-oauth\n  description: Read AI agents, runs and rules; set an agent's owner; draft a rule; change a rule's mode; shut an agent down\n- name: herd:people:leave\n  surface: mcp-oauth\n  description: Set or end a leave for a person in your organization\n- name: herd:risk:people\n  surface: mcp-oauth\n  description: Read named people's risk\n- name: herd:training:publish\n  surface: mcp-oauth\n  description: Add training drafts this connection created to your library, and create tracks from library trainings\n- name: herd:training:nudge\n  surface: mcp-oauth\n  description: Send a reminder to people who have not finished a training\
  \ or track\n- name: herd:training:assign\n  surface: mcp-oauth\n  description: Assign trainings and tracks to people and groups\n- name: herd:campaign:run\n  surface: mcp-oauth\n  description: Create, schedule, launch, pause and resume email phishing simulation campaigns\nnote: A client that asks for no scopes gets herd:read and herd:training:draft.\n"
source_yaml_url: https://artifacts.apis.io/herdsecurity-io/scopes/herdsecurity-io-scopes.yml
summary_line: 21 scopes
tags:
- Company
- Security Awareness Training
- Phishing Simulation
- Human Risk Management
- AI Governance
- Compliance
- MCP
- SCIM
token_bound: false
token_urls: []
---
