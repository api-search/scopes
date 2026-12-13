---
api_specs:
- filename: cliponit-app-account-api-openapi.yml
  format: yaml
  label: ClipOnIt Account API
  slug: cliponit-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-account-api-openapi.yml
- filename: cliponit-app-agents-api-openapi.yml
  format: yaml
  label: ClipOnIt Agents API
  slug: cliponit-app-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-agents-api-openapi.yml
- filename: cliponit-app-auth-api-openapi.yml
  format: yaml
  label: ClipOnIt Auth API
  slug: cliponit-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-auth-api-openapi.yml
- filename: cliponit-app-billing-api-openapi.yml
  format: yaml
  label: ClipOnIt Billing API
  slug: cliponit-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-billing-api-openapi.yml
- filename: cliponit-app-clips-api-openapi.yml
  format: yaml
  label: ClipOnIt Clips API
  slug: cliponit-app-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-clips-api-openapi.yml
- filename: cliponit-app-enrich-api-openapi.yml
  format: yaml
  label: ClipOnIt Enrich API
  slug: cliponit-app-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-enrich-api-openapi.yml
- filename: cliponit-app-explainer-api-openapi.yml
  format: yaml
  label: ClipOnIt Explainer API
  slug: cliponit-app-explainer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-explainer-api-openapi.yml
- filename: cliponit-app-smart-api-openapi.yml
  format: yaml
  label: ClipOnIt Smart API
  slug: cliponit-app-smart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-smart-api-openapi.yml
- filename: cliponit-app-tiktok-api-openapi.yml
  format: yaml
  label: ClipOnIt Tiktok API
  slug: cliponit-app-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-tiktok-api-openapi.yml
- filename: cliponit-app-videos-api-openapi.yml
  format: yaml
  label: ClipOnIt Videos API
  slug: cliponit-app-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliponit-app/openapi/cliponit-app-videos-api-openapi.yml
authorization_urls:
- https://cliponit.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: ClipOnIt Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ClipOnIt publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the ClipOnIt API on a user''s behalf.


  Tokens are issued from https://cliponit.app/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ClipOnIt
provider_slug: cliponit-app
schemes:
- description: 'OAuth 2.1 for MCP connectors (Claude.ai / Claude Desktop / Claude Code / ChatGPT): discovery at `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`, dynamic client registration (RFC 7591) at `/oauth/register`, PKCE S256 required, public clients only. Access tokens (`cko_…`, 1 h) are accepted everywhere a `ck_…` key is; refresh tokens (`ckr_…`, 90 days) rotate on use.'
  flows:
  - authorizationUrl: https://cliponit.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://cliponit.app/oauth/token
  name: OAuth2
  source: openapi/cliponit-app-openapi.yml
scope_count: 1
scope_names:
- clips
scopes:
- description: Import videos, read/edit clips, run exports (everything the API key allows)
  flows:
  - authorizationCode
  scope: clips
slug: cliponit-app-scopes
source_filename: cliponit-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: derived\nsource: openapi/cliponit-app-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/cliponit-app-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://cliponit.app/oauth/authorize\n    tokenUrl: https://cliponit.app/oauth/token\n  description: 'OAuth 2.1 for MCP connectors (Claude.ai / Claude Desktop / Claude Code / ChatGPT):\n    discovery at `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`,\n    dynamic client registration (RFC 7591) at `/oauth/register`, PKCE S256 required, public\n    clients only. Access tokens (`cko_…`, 1 h) are accepted everywhere a `ck_…` key is; refresh\n    tokens (`ckr_…`, 90 days) rotate on use.'\nscopes:\n- scope: clips\n  description: Import videos, read/edit clips, run exports (everything the API key allows)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/cliponit-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cliponit-app/scopes/cliponit-app-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Video
- Artificial Intelligence
- Short-Form Video
- Video Editing
- MCP
- Content Creation
- Social Media
token_bound: false
token_urls:
- https://cliponit.app/oauth/token
---
