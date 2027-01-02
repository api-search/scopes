---
api_specs:
- filename: wolven-ai-applications-api-openapi.yml
  format: yaml
  label: Wolven Applications API
  slug: wolven-ai-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-applications-api-openapi.yml
- filename: wolven-ai-candidates-api-openapi.yml
  format: yaml
  label: Wolven Candidates API
  slug: wolven-ai-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-candidates-api-openapi.yml
- filename: wolven-ai-company-api-openapi.yml
  format: yaml
  label: Wolven Company API
  slug: wolven-ai-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-company-api-openapi.yml
- filename: wolven-ai-dashboard-api-openapi.yml
  format: yaml
  label: Wolven Dashboard API
  slug: wolven-ai-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-dashboard-api-openapi.yml
- filename: wolven-ai-interviews-api-openapi.yml
  format: yaml
  label: Wolven Interviews API
  slug: wolven-ai-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-interviews-api-openapi.yml
- filename: wolven-ai-offers-and-feedback-api-openapi.yml
  format: yaml
  label: Wolven Offers and feedback API
  slug: wolven-ai-offers-and-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-offers-and-feedback-api-openapi.yml
- filename: wolven-ai-offices-api-openapi.yml
  format: yaml
  label: Wolven Offices API
  slug: wolven-ai-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-offices-api-openapi.yml
- filename: wolven-ai-profile-api-openapi.yml
  format: yaml
  label: Wolven Profile API
  slug: wolven-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-profile-api-openapi.yml
- filename: wolven-ai-public-jobs-api-openapi.yml
  format: yaml
  label: Wolven Public jobs API
  slug: wolven-ai-public-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-public-jobs-api-openapi.yml
- filename: wolven-ai-reports-api-openapi.yml
  format: yaml
  label: Wolven Reports API
  slug: wolven-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-reports-api-openapi.yml
- filename: wolven-ai-role-team-api-openapi.yml
  format: yaml
  label: Wolven Role team API
  slug: wolven-ai-role-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-role-team-api-openapi.yml
- filename: wolven-ai-roles-api-openapi.yml
  format: yaml
  label: Wolven Roles API
  slug: wolven-ai-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-roles-api-openapi.yml
- filename: wolven-ai-scheduling-api-openapi.yml
  format: yaml
  label: Wolven Scheduling API
  slug: wolven-ai-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-scheduling-api-openapi.yml
- filename: wolven-ai-scorecards-api-openapi.yml
  format: yaml
  label: Wolven Scorecards API
  slug: wolven-ai-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-scorecards-api-openapi.yml
- filename: wolven-ai-team-api-openapi.yml
  format: yaml
  label: Wolven Team API
  slug: wolven-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wolven-ai/openapi/wolven-ai-team-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Wolven Scopes
name_suffix: OAuth Scopes
note: Authorization is by the signed-in person’s Wolven role permissions, not by fine-grained scopes.
oauth_evidence: true
overview: 'Wolven publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wolven API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wolven
provider_slug: wolven-ai
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: wolven-ai-scopes
source_filename: wolven-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source: https://wolven.ai/.well-known/oauth-authorization-server

  applies_to: MCP https://wolven.ai/mcp/employers (OAuth); the REST API uses personal bearer keys without scopes

  scopes:

  - name: openid

  - name: profile

  - name: email

  - name: offline_access

  note: Authorization is by the signed-in person’s Wolven role permissions, not by fine-grained scopes.

  '
source_yaml_url: https://artifacts.apis.io/wolven-ai/scopes/wolven-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Applicant Tracking
- Recruiting
- Hiring
- Human Resources
- MCP
- Webhook
token_bound: false
token_urls: []
---
