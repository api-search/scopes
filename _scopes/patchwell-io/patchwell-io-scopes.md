---
api_specs:
- filename: patchwell-io-account-api-openapi.yml
  format: yaml
  label: Patchwell Account API
  slug: patchwell-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-account-api-openapi.yml
- filename: patchwell-io-batches-api-openapi.yml
  format: yaml
  label: Patchwell Batches API
  slug: patchwell-io-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-batches-api-openapi.yml
- filename: patchwell-io-clean-data-api-openapi.yml
  format: yaml
  label: Patchwell Clean Data API
  slug: patchwell-io-clean-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-clean-data-api-openapi.yml
- filename: patchwell-io-clip-api-openapi.yml
  format: yaml
  label: Patchwell Clip API
  slug: patchwell-io-clip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-clip-api-openapi.yml
- filename: patchwell-io-credits-api-openapi.yml
  format: yaml
  label: Patchwell Credits API
  slug: patchwell-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-credits-api-openapi.yml
- filename: patchwell-io-export-api-openapi.yml
  format: yaml
  label: Patchwell Export API
  slug: patchwell-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-export-api-openapi.yml
- filename: patchwell-io-jobs-api-openapi.yml
  format: yaml
  label: Patchwell Jobs API
  slug: patchwell-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-jobs-api-openapi.yml
- filename: patchwell-io-me-api-openapi.yml
  format: yaml
  label: Patchwell Me API
  slug: patchwell-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-me-api-openapi.yml
- filename: patchwell-io-presets-api-openapi.yml
  format: yaml
  label: Patchwell Presets API
  slug: patchwell-io-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-presets-api-openapi.yml
- filename: patchwell-io-quotes-api-openapi.yml
  format: yaml
  label: Patchwell Quotes API
  slug: patchwell-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-quotes-api-openapi.yml
- filename: patchwell-io-rename-api-openapi.yml
  format: yaml
  label: Patchwell Rename API
  slug: patchwell-io-rename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-rename-api-openapi.yml
- filename: patchwell-io-research-api-openapi.yml
  format: yaml
  label: Patchwell Research API
  slug: patchwell-io-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-research-api-openapi.yml
- filename: patchwell-io-run-api-openapi.yml
  format: yaml
  label: Patchwell Run API
  slug: patchwell-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-run-api-openapi.yml
- filename: patchwell-io-status-api-openapi.yml
  format: yaml
  label: Patchwell Status API
  slug: patchwell-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-status-api-openapi.yml
- filename: patchwell-io-tools-api-openapi.yml
  format: yaml
  label: Patchwell Tools API
  slug: patchwell-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-tools-api-openapi.yml
- filename: patchwell-io-transcribe-api-openapi.yml
  format: yaml
  label: Patchwell Transcribe API
  slug: patchwell-io-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-transcribe-api-openapi.yml
- filename: patchwell-io-webhooks-api-openapi.yml
  format: yaml
  label: Patchwell Webhooks API
  slug: patchwell-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patchwell-io/openapi/patchwell-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://patchwell.io/quickstart
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Patchwell Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Patchwell publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Patchwell API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Patchwell
provider_slug: patchwell-io
schemes: []
scope_count: 2
scope_names:
- tools
- catalog
scopes:
- description: scopes_supported in oauth-authorization-server and oauth-protected-resource (the MCP connector resource https://patchwell.io/connect/)
  flows: []
  scope: tools
- description: scopes_supported in oauth-authorization-server; the docs describe a list-only sign-in that lists tools, resources and prompts for a day and runs no tools
  flows: []
  scope: catalog
slug: patchwell-io-scopes
source_filename: patchwell-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Patchwell OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://patchwell.io/.well-known/oauth-authorization-server\nscopes:\n- name: tools\n  description: scopes_supported in oauth-authorization-server and oauth-protected-resource (the MCP connector resource https://patchwell.io/connect/)\n- name: catalog\n  description: scopes_supported in oauth-authorization-server; the docs describe a list-only sign-in that lists tools, resources and prompts for a day and runs no tools\ndocs: https://patchwell.io/quickstart\n"
source_yaml_url: https://artifacts.apis.io/patchwell-io/scopes/patchwell-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Transcription
- Speech-to-Text
- Research
- Data Cleaning
- MCP
- AI Agents
- x402
- Pay-per-call
token_bound: false
token_urls: []
---
