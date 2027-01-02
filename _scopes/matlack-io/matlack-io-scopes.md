---
api_specs:
- filename: matlack-io-account-api-openapi.yml
  format: yaml
  label: Matlack Account API
  slug: matlack-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-account-api-openapi.yml
- filename: matlack-io-customers-api-openapi.yml
  format: yaml
  label: Matlack Customers API
  slug: matlack-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-customers-api-openapi.yml
- filename: matlack-io-envelopes-api-openapi.yml
  format: yaml
  label: Matlack Envelopes API
  slug: matlack-io-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-envelopes-api-openapi.yml
- filename: matlack-io-me-api-openapi.yml
  format: yaml
  label: Matlack Me API
  slug: matlack-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-me-api-openapi.yml
- filename: matlack-io-openapi-json-api-openapi.yml
  format: yaml
  label: Matlack Openapi.json API
  slug: matlack-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-openapi-json-api-openapi.yml
- filename: matlack-io-proposals-api-openapi.yml
  format: yaml
  label: Matlack Proposals API
  slug: matlack-io-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-proposals-api-openapi.yml
- filename: matlack-io-templates-api-openapi.yml
  format: yaml
  label: Matlack Templates API
  slug: matlack-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-templates-api-openapi.yml
- filename: matlack-io-uploads-api-openapi.yml
  format: yaml
  label: Matlack Uploads API
  slug: matlack-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-uploads-api-openapi.yml
- filename: matlack-io-usage-api-openapi.yml
  format: yaml
  label: Matlack Usage API
  slug: matlack-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-usage-api-openapi.yml
- filename: matlack-io-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Matlack Webhook Deliveries API
  slug: matlack-io-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-webhook-deliveries-api-openapi.yml
- filename: matlack-io-webhooks-api-openapi.yml
  format: yaml
  label: Matlack Webhooks API
  slug: matlack-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://matlack.io/developers/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Matlack Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Matlack publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Matlack API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Matlack
provider_slug: matlack-io
schemes: []
scope_count: 2
scope_names:
- matlack.read
- matlack.draft
scopes:
- description: Lists and status.
  flows: []
  scope: matlack.read
- description: Preparing drafts and asking you to send. No permission lets an app send.
  flows: []
  scope: matlack.draft
slug: matlack-io-scopes
source_filename: matlack-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://matlack.io/.well-known/oauth-protected-resource\n- https://matlack.io/developers/authentication\ndocs: https://matlack.io/developers/authentication\napplies_to: MCP server https://matlack.io/api/mcp (the REST API uses bearer API keys with read or write scope)\nscopes:\n- name: matlack.read\n  description: Lists and status.\n- name: matlack.draft\n  description: Preparing drafts and asking you to send. No permission lets an app send.\napi_key_scopes:\n- name: read\n  source: GET /me key.scope enum\n- name: write\n  source: GET /me key.scope enum\n"
source_yaml_url: https://artifacts.apis.io/matlack-io/scopes/matlack-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- E-Signature
- Proposals
- Quotes
- PDF
- Documents
- MCP
- Webhook
token_bound: false
token_urls: []
---
