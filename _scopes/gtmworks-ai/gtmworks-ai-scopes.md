---
api_specs:
- filename: gtmworks-ai-change-api-openapi.yml
  format: yaml
  label: GTM Works Change API
  slug: gtmworks-ai-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-change-api-openapi.yml
- filename: gtmworks-ai-check-api-openapi.yml
  format: yaml
  label: GTM Works Check API
  slug: gtmworks-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-check-api-openapi.yml
- filename: gtmworks-ai-read-api-openapi.yml
  format: yaml
  label: GTM Works Read API
  slug: gtmworks-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-read-api-openapi.yml
authorization_urls:
- https://app.gtmworks.ai/gtm-context/oauth/authorize
description: ''
docs: https://app.gtmworks.ai/developers
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: GTM Works Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GTM Works publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the GTM Works API on a user''s behalf.


  Tokens are issued from https://app.gtmworks.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GTM Works
provider_slug: gtmworks-ai
schemes:
- description: 'Connect GTM Context: another company''s tool signs in for one workspace. Register with POST /gtm-context/oauth/register (RFC 7591, public client, PKCE S256). Metadata: /.well-known/oauth-authorization-server/api.'
  flows:
  - authorizationUrl: https://app.gtmworks.ai/gtm-context/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.gtmworks.ai/oauth/token
  name: connect
  source: openapi/gtmworks-ai-openapi.yml
scope_count: 5
scope_names:
- context:check
- context:propose
- context:read
- context:write
- audit
scopes:
- description: Fit checks, copy checks and scorecards
  flows:
  - authorizationCode
  scope: context:check
- description: Propose changes the customer approves
  flows:
  - authorizationCode
  scope: context:propose
- description: Read the GTM context
  flows:
  - authorizationCode
  scope: context:read
- description: API key permission that saves GTM context changes directly (when ticked on the key)
  flows: []
  scope: context:write
- description: Scope advertised by the Apollo.io Audit MCP server protected-resource metadata
  flows:
  - authorizationCode
  scope: audit
slug: gtmworks-ai-scopes
source_filename: gtmworks-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.gtmworks.ai/developers\nschemes:\n- name: connect\n  source: openapi/gtmworks-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.gtmworks.ai/gtm-context/oauth/authorize\n    tokenUrl: https://app.gtmworks.ai/oauth/token\n  description: 'Connect GTM Context: another company''s tool signs in for one workspace. Register with POST /gtm-context/oauth/register (RFC 7591, public client, PKCE S256). Metadata: /.well-known/oauth-authorization-server/api.'\nscopes:\n- scope: context:check\n  description: Fit checks, copy checks and scorecards\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gtmworks-ai-openapi.yml\n- scope: context:propose\n  description: Propose changes the customer approves\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gtmworks-ai-openapi.yml\n- scope: context:read\n  description: Read the GTM context\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/gtmworks-ai-openapi.yml\n- scope: context:write\n  description: API key permission that saves GTM context changes directly (when ticked on the key)\n  flows: []\n  sources:\n  - openapi/gtmworks-ai-openapi.yml (info.description)\n  - https://app.gtmworks.ai/developers\n- scope: audit\n  description: Scope advertised by the Apollo.io Audit MCP server protected-resource metadata\n  flows:\n  - authorizationCode\n  sources:\n  - https://app.gtmworks.ai/.well-known/oauth-protected-resource\ndocs: https://app.gtmworks.ai/developers\n"
source_yaml_url: https://artifacts.apis.io/gtmworks-ai/scopes/gtmworks-ai-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Company
- Sales
- Go-To-Market
- Outbound
- Apollo.io
- MCP
- Sales Intelligence
token_bound: false
token_urls:
- https://app.gtmworks.ai/oauth/token
---
