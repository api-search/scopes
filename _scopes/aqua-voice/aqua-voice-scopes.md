---
api_specs:
- filename: aqua-voice-customizations-api-openapi.yml
  format: yaml
  label: Aqua Voice Customizations API
  slug: aqua-voice-customizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-customizations-api-openapi.yml
- filename: aqua-voice-dictation-api-openapi.yml
  format: yaml
  label: Aqua Voice Dictation API
  slug: aqua-voice-dictation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-dictation-api-openapi.yml
- filename: aqua-voice-principal-api-openapi.yml
  format: yaml
  label: Aqua Voice Principal API
  slug: aqua-voice-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-principal-api-openapi.yml
- filename: aqua-voice-sessions-api-openapi.yml
  format: yaml
  label: Aqua Voice Sessions API
  slug: aqua-voice-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-sessions-api-openapi.yml
- filename: aqua-voice-settings-api-openapi.yml
  format: yaml
  label: Aqua Voice Settings API
  slug: aqua-voice-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-settings-api-openapi.yml
- filename: aqua-voice-transcription-api-openapi.yml
  format: yaml
  label: Aqua Voice Transcription API
  slug: aqua-voice-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-transcription-api-openapi.yml
authorization_urls: []
description: ''
docs: https://aquavoice.com/docs/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Aqua Voice Scopes
name_suffix: OAuth Scopes
note: OAuth tokens carry only read and write; API keys can be restricted to any of the four scopes. The spec declares an http bearer scheme and lists each operation's scope in x-scopes.
oauth_evidence: true
overview: 'Aqua Voice publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Aqua Voice API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Aqua Voice
provider_slug: aqua-voice
schemes: []
scope_count: 5
scope_names:
- read
- write
- dictation
- transcription
- openid
scopes:
- description: the read routes and the MCP read tools
  flows: []
  scope: read
- description: '`read`, and the routes that make changes'
  flows: []
  scope: write
- description: '`POST /dictations`'
  flows: []
  scope: dictation
- description: the transcription routes and `/models`
  flows: []
  scope: transcription
- description: Advertised in scopes_supported by the protected-resource metadata on api.aquavoice.com
  flows: []
  scope: openid
slug: aqua-voice-scopes
source_filename: aqua-voice-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Aqua Voice scopes\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://aquavoice.com/docs/api/openapi.yaml\ndocs: https://aquavoice.com/docs/api\nnote: OAuth tokens carry only read and write; API keys can be restricted to any of the four scopes. The spec declares an http bearer scheme and lists each operation's scope in x-scopes.\nscopes:\n- name: read\n  description: the read routes and the MCP read tools\n  applies_to:\n  - oauth\n  - api-key\n- name: write\n  description: '`read`, and the routes that make changes'\n  applies_to:\n  - oauth\n  - api-key\n- name: dictation\n  description: '`POST /dictations`'\n  applies_to:\n  - api-key\n- name: transcription\n  description: the transcription routes and `/models`\n  applies_to:\n  - api-key\n- name: openid\n  description: Advertised in scopes_supported by the protected-resource metadata on api.aquavoice.com\n  applies_to:\n  - oauth\n"
source_yaml_url: https://artifacts.apis.io/aqua-voice/scopes/aqua-voice-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Voice
- Dictation
- Speech-to-Text
- Transcription
- Artificial Intelligence
- MCP
- Productivity
token_bound: false
token_urls: []
---
