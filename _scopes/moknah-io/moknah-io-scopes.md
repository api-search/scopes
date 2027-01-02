---
api_specs:
- filename: moknah-io-mobile-api-openapi.yml
  format: yaml
  label: Moknah Mobile API
  slug: moknah-io-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-mobile-api-openapi.yml
- filename: moknah-io-notifications-api-openapi.yml
  format: yaml
  label: Moknah Notifications API
  slug: moknah-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-notifications-api-openapi.yml
- filename: moknah-io-process-text-api-openapi.yml
  format: yaml
  label: Moknah Process Text API
  slug: moknah-io-process-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-process-text-api-openapi.yml
- filename: moknah-io-stt-api-openapi.yml
  format: yaml
  label: Moknah STT API
  slug: moknah-io-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-stt-api-openapi.yml
- filename: moknah-io-tts-api-openapi.yml
  format: yaml
  label: Moknah TTS API
  slug: moknah-io-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-tts-api-openapi.yml
- filename: moknah-io-voices-api-openapi.yml
  format: yaml
  label: Moknah Voices API
  slug: moknah-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moknah-io/openapi/moknah-io-voices-api-openapi.yml
authorization_urls: []
description: ''
docs: https://moknah.io/docs/md/mcp/overview.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Moknah Scopes
name_suffix: OAuth Scopes
note: A token with no scopes (the OAuth default) can call every tool; a call outside the token scopes fails with SCOPE_DENIED.
oauth_evidence: true
overview: 'Moknah publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Moknah API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Moknah
provider_slug: moknah-io
schemes: []
scope_count: 9
scope_names:
- projects
- authoring
- voices
- generation
- cost
- docs
- feedback
- issues
- dubbing
scopes:
- description: List, read, create and delete Audio Studio projects
  flows: []
  scope: projects
- description: Chapters, lines, voice settings, AI review
  flows: []
  scope: authoring
- description: List voices and play samples
  flows: []
  scope: voices
- description: Text to speech, rendering, jobs, audio and exports
  flows: []
  scope: generation
- description: Estimates and balance
  flows: []
  scope: cost
- description: Listed in scopes_supported of the protected resource metadata; docs say documentation tools are not scoped
  flows: []
  scope: docs
- description: Listed in scopes_supported of the protected resource metadata
  flows: []
  scope: feedback
- description: Listed in scopes_supported of the protected resource metadata
  flows: []
  scope: issues
- description: Listed in scopes_supported of the protected resource metadata
  flows: []
  scope: dubbing
slug: moknah-io-scopes
source_filename: moknah-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://moknah.io/docs/md/mcp/overview.md\n- https://moknah.io/.well-known/oauth-protected-resource\ndocs: https://moknah.io/docs/md/mcp/overview.md\napplies_to: https://moknah.io/mcp\nscopes:\n- name: projects\n  description: List, read, create and delete Audio Studio projects\n- name: authoring\n  description: Chapters, lines, voice settings, AI review\n- name: voices\n  description: List voices and play samples\n- name: generation\n  description: Text to speech, rendering, jobs, audio and exports\n- name: cost\n  description: Estimates and balance\n- name: docs\n  description: Listed in scopes_supported of the protected resource metadata; docs say documentation tools are not scoped\n- name: feedback\n  description: Listed in scopes_supported of the protected resource metadata\n- name: issues\n  description: Listed in scopes_supported of the protected resource metadata\n- name: dubbing\n  description: Listed in scopes_supported\
  \ of the protected resource metadata\nnote: A token with no scopes (the OAuth default) can call every tool; a call outside the token scopes fails with SCOPE_DENIED.\n"
source_yaml_url: https://artifacts.apis.io/moknah-io/scopes/moknah-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Text-to-Speech
- Speech-to-Text
- Voice AI
- Arabic
- Audiobooks
- MCP
- Voice Cloning
token_bound: false
token_urls: []
---
