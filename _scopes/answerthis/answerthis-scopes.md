---
api_specs:
- filename: answerthis-api-keys-api-openapi.yml
  format: yaml
  label: AnswerThis API keys API
  slug: answerthis-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-api-keys-api-openapi.yml
- filename: answerthis-papers-and-uploads-api-openapi.yml
  format: yaml
  label: AnswerThis Papers and uploads API
  slug: answerthis-papers-and-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-papers-and-uploads-api-openapi.yml
- filename: answerthis-research-refreshes-api-openapi.yml
  format: yaml
  label: AnswerThis Research refreshes API
  slug: answerthis-research-refreshes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-research-refreshes-api-openapi.yml
- filename: answerthis-review-executions-api-openapi.yml
  format: yaml
  label: AnswerThis Review executions API
  slug: answerthis-review-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-review-executions-api-openapi.yml
- filename: answerthis-reviews-api-openapi.yml
  format: yaml
  label: AnswerThis Reviews API
  slug: answerthis-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-reviews-api-openapi.yml
- filename: answerthis-screening-and-extraction-jobs-api-openapi.yml
  format: yaml
  label: AnswerThis Screening and extraction jobs API
  slug: answerthis-screening-and-extraction-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-screening-and-extraction-jobs-api-openapi.yml
- filename: answerthis-screening-decisions-and-snapshots-api-openapi.yml
  format: yaml
  label: AnswerThis Screening decisions and snapshots API
  slug: answerthis-screening-decisions-and-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-screening-decisions-and-snapshots-api-openapi.yml
- filename: answerthis-usage-api-openapi.yml
  format: yaml
  label: AnswerThis Usage API
  slug: answerthis-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-usage-api-openapi.yml
authorization_urls: []
description: ''
docs: https://app.answerthis.io/api-docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AnswerThis Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AnswerThis publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AnswerThis API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AnswerThis
provider_slug: answerthis
schemes: []
scope_count: 13
scope_names:
- papers:read
- papers:write
- jobs:read
- jobs:write
- slr:read
- slr:write
- usage:read
- library:read
- library:write
- library:fulltext
- drafts:read
- drafts:write
- offline_access
scopes:
- description: ''
  flows: []
  scope: papers:read
- description: ''
  flows: []
  scope: papers:write
- description: ''
  flows: []
  scope: jobs:read
- description: ''
  flows: []
  scope: jobs:write
- description: ''
  flows: []
  scope: slr:read
- description: ''
  flows: []
  scope: slr:write
- description: ''
  flows: []
  scope: usage:read
- description: ''
  flows: []
  scope: library:read
- description: ''
  flows: []
  scope: library:write
- description: ''
  flows: []
  scope: library:fulltext
- description: ''
  flows: []
  scope: drafts:read
- description: ''
  flows: []
  scope: drafts:write
- description: ''
  flows: []
  scope: offline_access
slug: answerthis-scopes
source_filename: answerthis-scopes.yml
source_heading: OAuth Scopes
source_url: https://api.answerthis.io/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://api.answerthis.io/.well-known/oauth-authorization-server\nsources:\n- https://api.answerthis.io/.well-known/oauth-authorization-server\n- https://api.answerthis.io/.well-known/oauth-protected-resource/mcp\n- openapi/answerthis-openapi.yml (x-required-scopes)\nname: AnswerThis OAuth scopes\ndocs: https://app.answerthis.io/api-docs\nauthorization_server: https://api.answerthis.io\nscopes:\n- name: papers:read\n  operations:\n  - getPaper\n  - getPaperContent\n  - getUpload\n- name: papers:write\n  operations:\n  - addPapers\n  - unlinkPaper\n  - createUploads\n  - completeUploads\n- name: jobs:read\n  operations: []\n- name: jobs:write\n  operations:\n  - createScreeningJob\n  - createExtractionJob\n- name: slr:read\n  operations:\n  - listSlrUpdates\n  - getSlrUpdate\n  - listSlrVersions\n  - getSlrVersion\n  - getSlrVersionChanges\n  - getSlrRiskOfBias\n  - listSlrMetaAnalyses\n  - getSlrGrade\n  - getSlrWriteUp\n  -\
  \ getSlrPrisma\n  - getSlrSession\n  - listSlrPapers\n  - listSlrExecutions\n  - getSlrResults\n  - getExecution\n  - listExecutionJobs\n  - listExecutionSources\n  - listSlrScreeningDecisions\n  - getSlrSnapshot\n  - listSlrSnapshotResults\n  - listSlrSnapshotChanges\n  - refreshResearchProfile\n  - refreshSlrSession\n  - getResearchRefresh\n  - listResearchObservations\n  - listResearchObservationItems\n  - listResearchRefreshChanges\n- name: slr:write\n  operations:\n  - updateSlrReview\n  - confirmSlrUpdate\n  - cancelSlrUpdate\n  - listSlrMetaChoices\n  - createSlrSession\n  - editSlrSession\n  - countSlrSearch\n  - confirmSlrSearch\n  - startSlrFetch\n  - resumeSlrStep\n  - combineSlrMetaStudies\n  - skipSlrStep\n  - addSlrPapers\n  - attachSlrPdf\n  - cancelExecution\n  - updateSlrScreeningDecisions\n  - createSlrSnapshot\n  - refreshResearchProfile\n  - refreshSlrSession\n  - cancelResearchRefresh\n- name: usage:read\n  operations:\n  - getUsage\n- name: library:read\n  operations:\
  \ []\n- name: library:write\n  operations: []\n- name: library:fulltext\n  operations: []\n- name: drafts:read\n  operations: []\n- name: drafts:write\n  operations: []\n- name: offline_access\n  operations: []\n"
source_yaml_url: https://artifacts.apis.io/answerthis/scopes/answerthis-scopes.yml
summary_line: 13 scopes
tags:
- Company
- Research
- Academic Research
- Artificial Intelligence
- Literature Review
- Systematic Review
- Citations
- MCP
token_bound: false
token_urls: []
---
