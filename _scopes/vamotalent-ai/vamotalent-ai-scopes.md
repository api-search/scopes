---
api_specs:
- filename: vamotalent-ai-contacts-api-openapi.yml
  format: yaml
  label: Vamo Contacts API
  slug: vamotalent-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-contacts-api-openapi.yml
- filename: vamotalent-ai-deep-research-api-openapi.yml
  format: yaml
  label: Vamo Deep Research API
  slug: vamotalent-ai-deep-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-deep-research-api-openapi.yml
- filename: vamotalent-ai-developers-api-openapi.yml
  format: yaml
  label: Vamo Developers API
  slug: vamotalent-ai-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-developers-api-openapi.yml
- filename: vamotalent-ai-discover-api-openapi.yml
  format: yaml
  label: Vamo Discover API
  slug: vamotalent-ai-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-discover-api-openapi.yml
- filename: vamotalent-ai-pricing-api-openapi.yml
  format: yaml
  label: Vamo Pricing API
  slug: vamotalent-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-pricing-api-openapi.yml
- filename: vamotalent-ai-search-api-openapi.yml
  format: yaml
  label: Vamo Search API
  slug: vamotalent-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-search-api-openapi.yml
- filename: vamotalent-ai-shortlists-api-openapi.yml
  format: yaml
  label: Vamo Shortlists API
  slug: vamotalent-ai-shortlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-shortlists-api-openapi.yml
authorization_urls: []
description: ''
docs: https://vamotalent.com/docs/help/sign-in-or-api-key
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Vamo Scopes
name_suffix: OAuth Scopes
note: Vamo API keys are granted permissions in the app; each operation names the one permission it requires in x-vamo.entitlement. The OAuth authorization-server metadata (MCP sign-in) publishes no scopes_supported.
oauth_evidence: true
overview: 'Vamo publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Vamo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vamo
provider_slug: vamotalent-ai
schemes: []
scope_count: 10
scope_names:
- contact:create
- contact:read
- contact:update
- research:deep
- search:deep
- search:read
- shortlist:create
- shortlist:delete
- shortlist:read
- shortlist:update
scopes:
- description: ''
  flows: []
  scope: contact:create
- description: ''
  flows: []
  scope: contact:read
- description: ''
  flows: []
  scope: contact:update
- description: ''
  flows: []
  scope: research:deep
- description: ''
  flows: []
  scope: search:deep
- description: ''
  flows: []
  scope: search:read
- description: ''
  flows: []
  scope: shortlist:create
- description: ''
  flows: []
  scope: shortlist:delete
- description: ''
  flows: []
  scope: shortlist:read
- description: ''
  flows: []
  scope: shortlist:update
slug: vamotalent-ai-scopes
source_filename: vamotalent-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.vamotalent.ai/openapi.json\ndocs: https://vamotalent.com/docs/help/sign-in-or-api-key\nkind: key permissions (entitlements)\nnote: Vamo API keys are granted permissions in the app; each operation names the one permission it requires in x-vamo.entitlement. The OAuth authorization-server metadata (MCP sign-in) publishes no scopes_supported.\nscopes:\n- name: contact:create\n  operations:\n  - postV2Contacts\n- name: contact:read\n  operations:\n  - getV2DevelopersByDeveloperIdNotes\n  - getV2Contacts\n  - getV2ContactsByContactIdNotes\n- name: contact:update\n  operations:\n  - postV2ContactsByContactIdNotes\n  - patchV2ContactsByContactIdNotesByNoteId\n  - deleteV2ContactsByContactIdNotesByNoteId\n  - postV2ContactsDoNotContact\n- name: research:deep\n  operations:\n  - postV2DeepResearchJobs\n- name: search:deep\n  operations:\n  - getV2DeepResearchReportsDevelopersByLoginPdf\n  - getV2DeepResearchReportsReposByOwnerByNamePdf\n\
  \  - getV2DeepResearchReportsReposByOwnerByNameContributors\n  - getV2DeepResearchReportsDevelopersByLogin\n  - getV2DeepResearchReportsReposByOwnerByName\n- name: search:read\n  operations:\n  - postV2DevelopersSearch\n  - postV2DevelopersSearchValidate\n  - postV2DevelopersSimilar\n  - getV2DevelopersFields\n  - postV2Developers\n  - postV2DevelopersLookup\n  - getV2DevelopersEnrich\n  - getV2DevelopersEmails\n  - getV2DevelopersSummaries\n- name: shortlist:create\n  operations:\n  - postV2Shortlists\n- name: shortlist:delete\n  operations:\n  - deleteV2ShortlistsById\n- name: shortlist:read\n  operations:\n  - getV2DevelopersByDeveloperIdShortlists\n  - getV2Shortlists\n  - getV2ShortlistsById\n  - getV2ShortlistsByIdNotes\n- name: shortlist:update\n  operations:\n  - patchV2ShortlistsById\n  - postV2ShortlistsByIdMembers\n  - postV2ShortlistsByIdMembersRemove\n  - postV2ShortlistsByIdMembersMove\n  - postV2ShortlistsByIdMembersPin\n  - postV2ShortlistsByIdMembersCopy\n  - postV2ShortlistsByIdNotes\n"
source_yaml_url: https://artifacts.apis.io/vamotalent-ai/scopes/vamotalent-ai-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Recruiting
- Developer Search
- GitHub
- Talent Sourcing
- Hiring
- MCP
- Artificial Intelligence
- Job
token_bound: false
token_urls: []
---
