---
api_specs:
- filename: getagentvoice-com-account-api-openapi.yml
  format: yaml
  label: agent-voice Account API
  slug: getagentvoice-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-account-api-openapi.yml
- filename: getagentvoice-com-auth-api-openapi.yml
  format: yaml
  label: agent-voice Auth API
  slug: getagentvoice-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-auth-api-openapi.yml
- filename: getagentvoice-com-billing-api-openapi.yml
  format: yaml
  label: agent-voice Billing API
  slug: getagentvoice-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-billing-api-openapi.yml
- filename: getagentvoice-com-console-api-openapi.yml
  format: yaml
  label: agent-voice Console API
  slug: getagentvoice-com-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-console-api-openapi.yml
- filename: getagentvoice-com-healthz-api-openapi.yml
  format: yaml
  label: agent-voice Healthz API
  slug: getagentvoice-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-healthz-api-openapi.yml
- filename: getagentvoice-com-jobs-api-openapi.yml
  format: yaml
  label: agent-voice Jobs API
  slug: getagentvoice-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-jobs-api-openapi.yml
- filename: getagentvoice-com-public-api-openapi.yml
  format: yaml
  label: agent-voice Public API
  slug: getagentvoice-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-public-api-openapi.yml
- filename: getagentvoice-com-speech-api-openapi.yml
  format: yaml
  label: agent-voice Speech API
  slug: getagentvoice-com-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-speech-api-openapi.yml
- filename: getagentvoice-com-usage-api-openapi.yml
  format: yaml
  label: agent-voice Usage API
  slug: getagentvoice-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-usage-api-openapi.yml
- filename: getagentvoice-com-voices-api-openapi.yml
  format: yaml
  label: agent-voice Voices API
  slug: getagentvoice-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-voices-api-openapi.yml
authorization_urls: []
description: ''
docs: https://getagentvoice.com/docs/errors/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: agent-voice Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only bearer/API-key schemes; scopes are published in the OAuth authorization-server and protected-resource metadata and apply to API keys and MCP OAuth connections alike (403 insufficient_scope).
oauth_evidence: true
overview: 'agent-voice publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the agent-voice API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: agent-voice
provider_slug: getagentvoice-com
schemes: []
scope_count: 3
scope_names:
- speech
- voices
- jobs
scopes:
- description: Text to speech (POST /v1/speech, MCP speak, A2A speech tasks).
  flows: []
  scope: speech
- description: List voices (GET /v1/voices, MCP list_voices).
  flows: []
  scope: voices
- description: Long-form jobs (POST/GET/DELETE /v1/jobs, MCP create_job/get_job/list_jobs/cancel_job, A2A long-text tasks).
  flows: []
  scope: jobs
slug: getagentvoice-com-scopes
source_filename: getagentvoice-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: agent-voice OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://api.getagentvoice.com/.well-known/oauth-authorization-server\ndocs: https://getagentvoice.com/docs/errors/\nnote: The OpenAPI declares only bearer/API-key schemes; scopes are published in the OAuth authorization-server and protected-resource metadata and apply to API keys and MCP OAuth connections alike (403 insufficient_scope).\nscopes:\n- name: speech\n  description: Text to speech (POST /v1/speech, MCP speak, A2A speech tasks).\n- name: voices\n  description: List voices (GET /v1/voices, MCP list_voices).\n- name: jobs\n  description: Long-form jobs (POST/GET/DELETE /v1/jobs, MCP create_job/get_job/list_jobs/cancel_job, A2A long-text tasks).\n"
source_yaml_url: https://artifacts.apis.io/getagentvoice-com/scopes/getagentvoice-com-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Text-to-Speech
- Voice
- AI Agents
- MCP
- A2A
- Audio
- Vietnamese
token_bound: false
token_urls: []
---
