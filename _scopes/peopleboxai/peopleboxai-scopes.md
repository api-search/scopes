---
authorization_urls: []
description: ''
docs: https://help.peoplebox.ai/hc/peoplebox-help-center/articles/1792464447-connect-ai-assistants-to-peoplebox-mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Peoplebox.ai Scopes
name_suffix: OAuth Scopes
note: Scopes as documented in the MCP help article and served in the protected-resource and authorization-server metadata. Data access is governed by the user's Peoplebox role and record privacy settings, not by scopes.
oauth_evidence: true
overview: 'Peoplebox.ai publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Peoplebox.ai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Peoplebox.ai
provider_slug: peopleboxai
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile of the signed-in Peoplebox user.
  flows: []
  scope: profile
- description: Email address of the signed-in Peoplebox user.
  flows: []
  scope: email
- description: Refresh tokens (30 days, rotated on use).
  flows: []
  scope: offline_access
slug: peopleboxai-scopes
source_filename: peopleboxai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://help.peoplebox.ai/hc/peoplebox-help-center/articles/1792464447-connect-ai-assistants-to-peoplebox-mcp\ndocs: https://help.peoplebox.ai/hc/peoplebox-help-center/articles/1792464447-connect-ai-assistants-to-peoplebox-mcp\nauthorization_server: https://ai.peoplebox.ai\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile of the signed-in Peoplebox user.\n- name: email\n  description: Email address of the signed-in Peoplebox user.\n- name: offline_access\n  description: Refresh tokens (30 days, rotated on use).\nnote: Scopes as documented in the MCP help article and served in the protected-resource and authorization-server\n  metadata. Data access is governed by the user's Peoplebox role and record privacy settings, not by scopes.\n"
source_yaml_url: https://artifacts.apis.io/peopleboxai/scopes/peopleboxai-scopes.yml
summary_line: 4 scopes
tags:
- Talent Management
- Performance Management
- AI Hiring
- Employee Engagement
- OKRs
- Compensation Planning
- Applicant Tracking
- Resume Screening
- MCP
- Human Resources
token_bound: false
token_urls: []
---
