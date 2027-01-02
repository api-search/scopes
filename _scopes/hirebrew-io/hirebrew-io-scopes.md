---
api_specs:
- filename: hirebrew-io-openapi-generated.yml
  format: yaml
  label: HireBrew Jobs API
  slug: hirebrew-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirebrew-io/openapi/_ae-authored/hirebrew-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://hirebrew.io/static/skills/hirebrew/SKILL.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: HireBrew Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'HireBrew publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the HireBrew API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HireBrew
provider_slug: hirebrew-io
schemes: []
scope_count: 10
scope_names:
- jobs:read
- matching:read
- applications:read
- applications:write
- resume:read
- resume:write
- application_facts:read
- application_facts:write
- application_answers:read
- application_answers:write
scopes:
- description: Search jobs and read job details (search_jobs, get_job)
  flows: []
  scope: jobs:read
- description: Ranked matches by profile (get_matches)
  flows: []
  scope: matching:read
- description: Read Tracker entries and stats
  flows: []
  scope: applications:read
- description: 'Tracker writes: save_application, add_application_event, remove_application_event, open_job_source'
  flows: []
  scope: applications:write
- description: Read Master and tailored CVs
  flows: []
  scope: resume:read
- description: Save Master or tailored CVs
  flows: []
  scope: resume:write
- description: Read confirmed standard application facts
  flows: []
  scope: application_facts:read
- description: Save standard application facts
  flows: []
  scope: application_facts:write
- description: Read saved custom answers
  flows: []
  scope: application_answers:read
- description: Save custom answers
  flows: []
  scope: application_answers:write
slug: hirebrew-io-scopes
source_filename: hirebrew-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: HireBrew OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://hirebrew.io/.well-known/oauth-protected-resource\n- https://hirebrew.io/.well-known/oauth-authorization-server\n- https://hirebrew.io/static/skills/hirebrew/SKILL.md\ndocs: https://hirebrew.io/static/skills/hirebrew/SKILL.md\nscopes:\n- name: jobs:read\n  description: Search jobs and read job details (search_jobs, get_job)\n- name: matching:read\n  description: Ranked matches by profile (get_matches)\n- name: applications:read\n  description: Read Tracker entries and stats\n- name: applications:write\n  description: 'Tracker writes: save_application, add_application_event, remove_application_event, open_job_source'\n- name: resume:read\n  description: Read Master and tailored CVs\n- name: resume:write\n  description: Save Master or tailored CVs\n- name: application_facts:read\n  description: Read confirmed standard application facts\n- name: application_facts:write\n  description: Save\
  \ standard application facts\n- name: application_answers:read\n  description: Read saved custom answers\n- name: application_answers:write\n  description: Save custom answers\n"
source_yaml_url: https://artifacts.apis.io/hirebrew-io/scopes/hirebrew-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Job
- Job Search
- Recruiting
- Careers
- MCP
- Labor Market
token_bound: false
token_urls: []
---
