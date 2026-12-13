---
api_specs:
- filename: lazybird-app-auth-api-openapi.yml
  format: yaml
  label: Lazybird Auth API
  slug: lazybird-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-auth-api-openapi.yml
- filename: lazybird-app-checkout-api-openapi.yml
  format: yaml
  label: Lazybird Checkout API
  slug: lazybird-app-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-checkout-api-openapi.yml
- filename: lazybird-app-generate-speech-api-openapi.yml
  format: yaml
  label: Lazybird Generate Speech API
  slug: lazybird-app-generate-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-generate-speech-api-openapi.yml
- filename: lazybird-app-me-api-openapi.yml
  format: yaml
  label: Lazybird Me API
  slug: lazybird-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-me-api-openapi.yml
- filename: lazybird-app-music-api-openapi.yml
  format: yaml
  label: Lazybird Music API
  slug: lazybird-app-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-music-api-openapi.yml
- filename: lazybird-app-projects-api-openapi.yml
  format: yaml
  label: Lazybird Projects API
  slug: lazybird-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-projects-api-openapi.yml
- filename: lazybird-app-status-api-openapi.yml
  format: yaml
  label: Lazybird Status API
  slug: lazybird-app-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-status-api-openapi.yml
- filename: lazybird-app-stock-api-openapi.yml
  format: yaml
  label: Lazybird Stock API
  slug: lazybird-app-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-stock-api-openapi.yml
- filename: lazybird-app-voices-api-openapi.yml
  format: yaml
  label: Lazybird Voices API
  slug: lazybird-app-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-voices-api-openapi.yml
- filename: lazybird-app-jobs-api-openapi.yml
  format: yaml
  label: Lazybird Jobs API
  slug: lazybird-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-jobs-api-openapi.yml
- filename: lazybird-app-avatars-api-openapi.yml
  format: yaml
  label: Lazybird Avatars API
  slug: lazybird-app-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybird-app/openapi/lazybird-app-avatars-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.lazybird.app/docs/api-reference#team-api-keys
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Lazybird Scopes
name_suffix: OAuth Scopes
note: Scopes apply to team API keys; personal keys can call everything. The MCP OAuth resource advertises the single scope lazybird.
oauth_evidence: true
overview: 'Lazybird publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Lazybird API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Lazybird
provider_slug: lazybird-app
schemes: []
scope_count: 7
scope_names:
- projects:read
- projects:write
- exports
- speech
- voices:read
- voices:write
- lazybird
scopes:
- description: ''
  flows: []
  scope: projects:read
- description: ''
  flows: []
  scope: projects:write
- description: ''
  flows: []
  scope: exports
- description: ''
  flows: []
  scope: speech
- description: ''
  flows: []
  scope: voices:read
- description: ''
  flows: []
  scope: voices:write
- description: ''
  flows: []
  scope: lazybird
slug: lazybird-app-scopes
source_filename: lazybird-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: searched\nsource: https://www.lazybird.app/docs/api-reference\ndocs: https://www.lazybird.app/docs/api-reference#team-api-keys\nname: Lazybird scopes\nnote: Scopes apply to team API keys; personal keys can call everything. The MCP OAuth resource advertises the single scope lazybird.\nscopes:\n- name: projects:read\n- name: projects:write\n- name: exports\n- name: speech\n- name: voices:read\n- name: voices:write\n- name: lazybird\n  surface: mcp-oauth\n  source: https://api.lazybird.app/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/lazybird-app/scopes/lazybird-app-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Artificial Intelligence
- Voiceover
- Text-to-Speech
- Creator Tools
- Multilingual
- MCP
- Voice Cloning
token_bound: false
token_urls: []
---
