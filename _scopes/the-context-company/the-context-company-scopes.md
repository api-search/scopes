---
api_specs:
- filename: the-context-company-openapi-generated.yml
  format: yaml
  label: The Context Company REST API
  slug: the-context-company-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-context-company/openapi/_ae-authored/the-context-company-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: The Context Company Scopes
name_suffix: OAuth Scopes
note: OAuth protects the MCP server (protected resource https://api.thecontext.company/mcp). scopes_supported read from the authorization server metadata; API keys carry a separate dev/prod access scope documented on the API page.
oauth_evidence: true
overview: 'The Context Company publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the The Context Company API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: The Context Company
provider_slug: the-context-company
schemes: []
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
slug: the-context-company-scopes
source_filename: the-context-company-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: The Context Company OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://api.thecontext.company/.well-known/oauth-authorization-server\nauthorization_server: https://auth.thecontextcompany.com\nscopes:\n- name: email\n- name: offline_access\n- name: openid\n- name: profile\napi_key_scopes:\n  docs: https://www.thecontextcompany.com/docs/access-data/api\n  values:\n  - Dev only\n  - Prod only\n  - Dev + Prod\nnote: OAuth protects the MCP server (protected resource https://api.thecontext.company/mcp). scopes_supported read from the authorization server metadata; API keys carry a separate dev/prod access scope\n  documented on the API page.\n"
source_yaml_url: https://artifacts.apis.io/the-context-company/scopes/the-context-company-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Agents
- Observability
- LLM Observability
- Tracing
- Analytics
- MCP
- OpenTelemetry
- Developer Tools
token_bound: false
token_urls: []
---
