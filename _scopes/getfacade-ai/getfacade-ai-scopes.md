---
api_specs:
- filename: getfacade-ai-account-api-openapi.yml
  format: yaml
  label: GetFacade Account API
  slug: getfacade-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-account-api-openapi.yml
- filename: getfacade-ai-albums-api-openapi.yml
  format: yaml
  label: GetFacade Albums API
  slug: getfacade-ai-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-albums-api-openapi.yml
- filename: getfacade-ai-buildings-api-openapi.yml
  format: yaml
  label: GetFacade Buildings API
  slug: getfacade-ai-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-buildings-api-openapi.yml
- filename: getfacade-ai-designs-api-openapi.yml
  format: yaml
  label: GetFacade Designs API
  slug: getfacade-ai-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-designs-api-openapi.yml
- filename: getfacade-ai-estimates-api-openapi.yml
  format: yaml
  label: GetFacade Estimates API
  slug: getfacade-ai-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-estimates-api-openapi.yml
- filename: getfacade-ai-feedback-api-openapi.yml
  format: yaml
  label: GetFacade Feedback API
  slug: getfacade-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-feedback-api-openapi.yml
- filename: getfacade-ai-jobs-api-openapi.yml
  format: yaml
  label: GetFacade Jobs API
  slug: getfacade-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-jobs-api-openapi.yml
- filename: getfacade-ai-reference-api-openapi.yml
  format: yaml
  label: GetFacade Reference API
  slug: getfacade-ai-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-reference-api-openapi.yml
- filename: getfacade-ai-renders-api-openapi.yml
  format: yaml
  label: GetFacade Renders API
  slug: getfacade-ai-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-renders-api-openapi.yml
- filename: getfacade-ai-views-api-openapi.yml
  format: yaml
  label: GetFacade Views API
  slug: getfacade-ai-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-views-api-openapi.yml
- filename: getfacade-ai-wallet-api-openapi.yml
  format: yaml
  label: GetFacade Wallet API
  slug: getfacade-ai-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-wallet-api-openapi.yml
authorization_urls:
- https://api.getfacade.ai/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: GetFacade Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GetFacade publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the GetFacade API on a user''s behalf.


  Tokens are issued from https://api.getfacade.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GetFacade
provider_slug: getfacade-ai
schemes:
- description: 'Sign-in for MCP clients connecting by URL (https://app.getfacade.ai/mcp). The person signs in

    to their GetFacade account and sets a spend cap for the connection; the access token then

    works exactly like an agent key with that cap, and appears among the account''s agent keys,

    where it can be revoked. Clients register themselves (RFC 7591) and use PKCE (S256).'
  flows:
  - authorizationUrl: https://api.getfacade.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.getfacade.ai/oauth/token
  name: connector
  source: openapi/getfacade-ai-openapi.yaml
scope_count: 1
scope_names:
- agent
scopes:
- description: Work with buildings, photos, designs, estimates and albums within the spend cap
  flows:
  - authorizationCode
  scope: agent
slug: getfacade-ai-scopes
source_filename: getfacade-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/getfacade-ai-openapi.yaml\nschemes:\n- name: connector\n  source: openapi/getfacade-ai-openapi.yaml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.getfacade.ai/oauth/authorize\n    tokenUrl: https://api.getfacade.ai/oauth/token\n  description: |-\n    Sign-in for MCP clients connecting by URL (https://app.getfacade.ai/mcp). The person signs in\n    to their GetFacade account and sets a spend cap for the connection; the access token then\n    works exactly like an agent key with that cap, and appears among the account's agent keys,\n    where it can be revoked. Clients register themselves (RFC 7591) and use PKCE (S256).\nscopes:\n- scope: agent\n  description: Work with buildings, photos, designs, estimates and albums within the spend cap\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/getfacade-ai-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/getfacade-ai/scopes/getfacade-ai-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Artificial Intelligence
- Architecture
- Real Estate
- Design
token_bound: false
token_urls:
- https://api.getfacade.ai/oauth/token
---
