---
authorization_urls: []
description: ''
docs: https://docs.governgpt.com/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GovernGPT Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GovernGPT publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the GovernGPT API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GovernGPT
provider_slug: governgpt
schemes: []
scope_count: 1
scope_names:
- search:org_data
scopes:
- description: Read-only, organization-scoped search of the firm's approved GovernGPT documents. This is the only scope supported by the MCP server; requesting additional scopes is rejected with 400 invalid_request.
  flows: []
  scope: search:org_data
slug: governgpt-scopes
source_filename: governgpt-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.governgpt.com/authentication\ndocs: https://docs.governgpt.com/authentication\nscopes:\n- name: search:org_data\n  description: Read-only, organization-scoped search of the firm's approved GovernGPT documents. This is the only scope supported by the MCP server; requesting additional scopes is rejected with 400 invalid_request.\n  operations: [search_governgpt, list_database_contents]\n"
source_yaml_url: https://artifacts.apis.io/governgpt/scopes/governgpt-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- Due Diligence
- RFP
- Investor Relations
- Asset Management
- Fundraising
- MCP
token_bound: false
token_urls: []
---
