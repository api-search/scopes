---
authorization_urls: []
description: ''
docs: https://gaugely.io/guides/connect-claude-chatgpt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Gaugely Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Gaugely publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gaugely API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gaugely
provider_slug: gaugely-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- offline_access
scopes:
- description: 'Read: See your jobs, interview packs, candidates and their contact details, scorecards, rankings, and the opted-in talent pool. (consent-screen choice "Allow read-only access")'
  flows: []
  scope: mcp:read
- description: 'Make changes: Create jobs and interviews, invite candidates (they get an email from us), record hiring decisions, and close a job and email feedback to candidates who were not hired. (consent-screen choice "Allow access")'
  flows: []
  scope: mcp:write
- description: Listed in the authorization server scopes_supported; issues refresh tokens (refresh_token grant is supported). Not described in the docs.
  flows: []
  scope: offline_access
slug: gaugely-io-scopes
source_filename: gaugely-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://gaugely.io/.well-known/oauth-protected-resource/api/mcp/mcp\n- https://gaugely.io/.well-known/oauth-authorization-server\n- https://gaugely.io/guides/connect-claude-chatgpt\ndocs: https://gaugely.io/guides/connect-claude-chatgpt\nscopes:\n- name: mcp:read\n  description: 'Read: See your jobs, interview packs, candidates and their contact details, scorecards, rankings,\n    and the opted-in talent pool. (consent-screen choice \"Allow read-only access\")'\n- name: mcp:write\n  description: 'Make changes: Create jobs and interviews, invite candidates (they get an email from us), record\n    hiring decisions, and close a job and email feedback to candidates who were not hired. (consent-screen choice\n    \"Allow access\")'\n- name: offline_access\n  description: Listed in the authorization server scopes_supported; issues refresh tokens (refresh_token grant is\n    supported). Not described in the docs.\n"
source_yaml_url: https://artifacts.apis.io/gaugely-io/scopes/gaugely-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Hiring
- Recruiting
- AI Interviews
- Applicant Tracking
- MCP
- Human Resources
token_bound: false
token_urls: []
---
