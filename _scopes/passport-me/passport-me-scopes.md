---
api_specs:
- filename: passport-me-analytics-api-openapi.yml
  format: yaml
  label: Passport.Me Analytics API
  slug: passport-me-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-analytics-api-openapi.yml
- filename: passport-me-discovery-api-openapi.yml
  format: yaml
  label: Passport.Me Discovery API
  slug: passport-me-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-discovery-api-openapi.yml
- filename: passport-me-mcp-api-openapi.yml
  format: yaml
  label: Passport.Me MCP API
  slug: passport-me-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-mcp-api-openapi.yml
- filename: passport-me-oauth-api-openapi.yml
  format: yaml
  label: Passport.Me OAuth API
  slug: passport-me-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-oauth-api-openapi.yml
- filename: passport-me-session-api-openapi.yml
  format: yaml
  label: Passport.Me Session API
  slug: passport-me-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-session-api-openapi.yml
authorization_urls:
- https://passport.me/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Passport.Me Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Passport.Me publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Passport.Me API on a user''s behalf.


  Tokens are issued from https://passport.me/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Passport.Me
provider_slug: passport-me
schemes:
- flows:
  - authorizationUrl: https://passport.me/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://passport.me/oauth/token
  name: passportOAuth
  source: openapi/passport-me-openapi.json
scope_count: 1
scope_names:
- passport.mcp
scopes:
- description: Call MCP tools against the user's Passport (read-only).
  flows:
  - authorizationCode
  scope: passport.mcp
slug: passport-me-scopes
source_filename: passport-me-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/passport-me-openapi.json\nschemes:\n- name: passportOAuth\n  source: openapi/passport-me-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://passport.me/oauth/authorize\n    tokenUrl: https://passport.me/oauth/token\nscopes:\n- scope: passport.mcp\n  description: Call MCP tools against the user's Passport (read-only).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/passport-me-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/passport-me/scopes/passport-me-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Identity
- Authentication
- Artificial Intelligence
- Data Integration
- Privacy
token_bound: false
token_urls:
- https://passport.me/oauth/token
---
