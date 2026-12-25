---
api_specs:
- filename: carimage-dev-3d-models-api-openapi.yml
  format: yaml
  label: Car Image API 3D models API
  slug: carimage-dev-3d-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-3d-models-api-openapi.yml
- filename: carimage-dev-account-api-openapi.yml
  format: yaml
  label: Car Image API Account API
  slug: carimage-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-account-api-openapi.yml
- filename: carimage-dev-agents-api-openapi.yml
  format: yaml
  label: Car Image API Agents API
  slug: carimage-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-agents-api-openapi.yml
- filename: carimage-dev-auth-api-openapi.yml
  format: yaml
  label: Car Image API Auth API
  slug: carimage-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-auth-api-openapi.yml
- filename: carimage-dev-billing-api-openapi.yml
  format: yaml
  label: Car Image API Billing API
  slug: carimage-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-billing-api-openapi.yml
- filename: carimage-dev-catalog-api-openapi.yml
  format: yaml
  label: Car Image API Catalog API
  slug: carimage-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-catalog-api-openapi.yml
- filename: carimage-dev-feedback-api-openapi.yml
  format: yaml
  label: Car Image API Feedback API
  slug: carimage-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-feedback-api-openapi.yml
- filename: carimage-dev-image-packs-api-openapi.yml
  format: yaml
  label: Car Image API Image Packs API
  slug: carimage-dev-image-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-image-packs-api-openapi.yml
- filename: carimage-dev-images-api-openapi.yml
  format: yaml
  label: Car Image API Images API
  slug: carimage-dev-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-images-api-openapi.yml
- filename: carimage-dev-legacy-api-openapi.yml
  format: yaml
  label: Car Image API Legacy API
  slug: carimage-dev-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-legacy-api-openapi.yml
- filename: carimage-dev-quality-api-openapi.yml
  format: yaml
  label: Car Image API Quality API
  slug: carimage-dev-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-quality-api-openapi.yml
- filename: carimage-dev-reviews-api-openapi.yml
  format: yaml
  label: Car Image API Reviews API
  slug: carimage-dev-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-reviews-api-openapi.yml
- filename: carimage-dev-signed-urls-api-openapi.yml
  format: yaml
  label: Car Image API Signed URLs API
  slug: carimage-dev-signed-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-signed-urls-api-openapi.yml
- filename: carimage-dev-vin-api-openapi.yml
  format: yaml
  label: Car Image API VIN API
  slug: carimage-dev-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-vin-api-openapi.yml
- filename: carimage-dev-webhooks-api-openapi.yml
  format: yaml
  label: Car Image API Webhooks API
  slug: carimage-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://carimage.dev/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Car Image API Scopes
name_suffix: OAuth Scopes
note: Scopes attach to cimg_ API keys and to OAuth 2.1 connected apps on the remote MCP server; the OpenAPI declares no oauth2 scheme. Dashboard keys get images:read + account:read; CLI-login keys get images:read, account:read and billing:write; connected MCP apps get images:read and account:read.
oauth_evidence: true
overview: 'Car Image API publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Car Image API API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Car Image API
provider_slug: carimage-dev
schemes: []
scope_count: 4
scope_names:
- images:read
- account:read
- billing:write
- billing:purchase
scopes:
- description: Images and signed URLs.
  flows: []
  scope: images:read
- description: Account and resolve.
  flows: []
  scope: account:read
- description: Stripe URLs only; cannot charge anything.
  flows: []
  scope: billing:write
- description: Off by default; the owner turns it on per key in the dashboard to let an agent pay with a payment token.
  flows: []
  scope: billing:purchase
slug: carimage-dev-scopes
source_filename: carimage-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://carimage.dev/llms-full.txt\ndocs: https://carimage.dev/docs/authentication\nnote: Scopes attach to cimg_ API keys and to OAuth 2.1 connected apps on the remote MCP server; the OpenAPI declares no oauth2 scheme. Dashboard keys get images:read + account:read; CLI-login keys get images:read, account:read and billing:write; connected MCP apps get images:read and account:read.\nscopes:\n- name: images:read\n  description: Images and signed URLs.\n- name: account:read\n  description: Account and resolve.\n- name: billing:write\n  description: Stripe URLs only; cannot charge anything.\n- name: billing:purchase\n  description: Off by default; the owner turns it on per key in the dashboard to let an agent pay with a payment token.\n  source: openapi/carimage-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/carimage-dev/scopes/carimage-dev-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Automotive
- Vehicle Images
- Images
- Car Data
- VIN Decoding
- Dealers
- Marketplaces
- MCP
token_bound: false
token_urls: []
---
