---
api_specs:
- filename: voicelabs-now-openapi-generated.yml
  format: yaml
  label: VoiceLabs API
  slug: voicelabs-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/_ae-authored/voicelabs-now-openapi-generated.yml
- filename: voicelabs-now-generation-api-openapi.yml
  format: yaml
  label: VoiceLabs Generation API
  slug: voicelabs-now-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-generation-api-openapi.yml
- filename: voicelabs-now-voice-cloning-api-openapi.yml
  format: yaml
  label: VoiceLabs Voice cloning API
  slug: voicelabs-now-voice-cloning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-voice-cloning-api-openapi.yml
- filename: voicelabs-now-voices-history-api-openapi.yml
  format: yaml
  label: VoiceLabs Voices & history API
  slug: voicelabs-now-voices-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-voices-history-api-openapi.yml
authorization_urls:
- https://app.voicelabs.now/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: VoiceLabs Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'VoiceLabs publishes 9 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the VoiceLabs API on a user''s behalf.


  Tokens are issued from https://app.voicelabs.now/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VoiceLabs
provider_slug: voicelabs-now
schemes:
- description: OAuth 2.1 (authorization code with PKCE and dynamic client registration) — the same authorization server the VoiceLabs MCP server uses. Use this when an application acts on behalf of ITS OWN users, so each of them consents and can revoke independently. Use an API key when the application acts on behalf of the account that issued the key.
  flows:
  - authorizationUrl: https://app.voicelabs.now/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://app.voicelabs.now/api/auth/oauth2/token
  name: oauth2
  source: openapi/voicelabs-now-openapi.yml
scope_count: 9
scope_names:
- account:manage
- billing:manage
- connections:manage
- keys:manage
- support:write
- voice:clone
- voice:delete
- voice:generate
- voice:read
scopes:
- description: Read and change your profile and notification preferences, export your data, and delete your account.
  flows:
  - authorizationCode
  scope: account:manage
- description: See your plan and usage, start an upgrade, and cancel, resume or refund your subscription.
  flows:
  - authorizationCode
  scope: billing:manage
- description: See and disconnect connected apps (Slack, the browser extension, AI apps) and get links to connect more.
  flows:
  - authorizationCode
  scope: connections:manage
- description: Create, rotate and revoke API keys.
  flows:
  - authorizationCode
  scope: keys:manage
- description: Contact VoiceLabs support and report content on your behalf.
  flows:
  - authorizationCode
  scope: support:write
- description: Create a cloned voice from a recording you provide
  flows:
  - authorizationCode
  scope: voice:clone
- description: Delete voice profiles and captures from your account.
  flows:
  - authorizationCode
  scope: voice:delete
- description: Generate speech, transcribe audio, and add built-in (preset) voices to your account on your behalf. Cannot clone a real person's voice.
  flows:
  - authorizationCode
  scope: voice:generate
- description: Read your voices, profiles, and past generations.
  flows:
  - authorizationCode
  scope: voice:read
slug: voicelabs-now-scopes
source_filename: voicelabs-now-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/voicelabs-now-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/voicelabs-now-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.voicelabs.now/api/auth/oauth2/authorize\n    tokenUrl: https://app.voicelabs.now/api/auth/oauth2/token\n  description: OAuth 2.1 (authorization code with PKCE and dynamic client registration) — the\n    same authorization server the VoiceLabs MCP server uses. Use this when an application acts\n    on behalf of ITS OWN users, so each of them consents and can revoke independently. Use an\n    API key when the application acts on behalf of the account that issued the key.\nscopes:\n- scope: account:manage\n  description: Read and change your profile and notification preferences, export your data,\n    and delete your account.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n- scope: billing:manage\n  description: See\
  \ your plan and usage, start an upgrade, and cancel, resume or refund your\n    subscription.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n- scope: connections:manage\n  description: See and disconnect connected apps (Slack, the browser extension, AI apps) and\n    get links to connect more.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n- scope: keys:manage\n  description: Create, rotate and revoke API keys.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n- scope: support:write\n  description: Contact VoiceLabs support and report content on your behalf.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n- scope: voice:clone\n  description: Create a cloned voice from a recording you provide\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n- scope: voice:delete\n  description: Delete voice profiles and captures\
  \ from your account.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n- scope: voice:generate\n  description: Generate speech, transcribe audio, and add built-in (preset) voices to your account\n    on your behalf. Cannot clone a real person's voice.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n- scope: voice:read\n  description: Read your voices, profiles, and past generations.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voicelabs-now-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/voicelabs-now/scopes/voicelabs-now-scopes.yml
summary_line: 9 scopes · authorizationCode
tags:
- Text-to-Speech
- Voice Cloning
- AI Studio
- Browser-Based
- Cloud GPU
- Synthetic Audio
token_bound: false
token_urls:
- https://app.voicelabs.now/api/auth/oauth2/token
---
