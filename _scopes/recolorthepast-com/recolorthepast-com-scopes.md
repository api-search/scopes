---
api_specs:
- filename: recolorthepast-com-ai-photo-help-api-openapi.yml
  format: yaml
  label: Recolor the Past Ai Photo Help API
  slug: recolorthepast-com-ai-photo-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-ai-photo-help-api-openapi.yml
- filename: recolorthepast-com-ai-photo-tools-api-openapi.yml
  format: yaml
  label: Recolor the Past Ai Photo Tools API
  slug: recolorthepast-com-ai-photo-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-ai-photo-tools-api-openapi.yml
- filename: recolorthepast-com-checkout-api-openapi.yml
  format: yaml
  label: Recolor the Past Checkout API
  slug: recolorthepast-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-checkout-api-openapi.yml
- filename: recolorthepast-com-features-api-openapi.yml
  format: yaml
  label: Recolor the Past Features API
  slug: recolorthepast-com-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-features-api-openapi.yml
- filename: recolorthepast-com-images-api-openapi.yml
  format: yaml
  label: Recolor the Past Images API
  slug: recolorthepast-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-images-api-openapi.yml
- filename: recolorthepast-com-jobs-api-openapi.yml
  format: yaml
  label: Recolor the Past Jobs API
  slug: recolorthepast-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-jobs-api-openapi.yml
- filename: recolorthepast-com-me-api-openapi.yml
  format: yaml
  label: Recolor the Past Me API
  slug: recolorthepast-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-me-api-openapi.yml
- filename: recolorthepast-com-packs-api-openapi.yml
  format: yaml
  label: Recolor the Past Packs API
  slug: recolorthepast-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-packs-api-openapi.yml
- filename: recolorthepast-com-subscription-api-openapi.yml
  format: yaml
  label: Recolor the Past Subscription API
  slug: recolorthepast-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-subscription-api-openapi.yml
authorization_urls:
- https://recolorthepast.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Recolor the Past Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Recolor the Past publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Recolor the Past API on a user''s behalf.


  Tokens are issued from https://api.recolorthepast.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Recolor the Past
provider_slug: recolorthepast-com
schemes:
- description: 'OAuth 2.1 with PKCE (S256). Discovery: https://api.recolorthepast.com/.well-known/oauth-authorization-server; dynamic client registration: https://api.recolorthepast.com/oauth/register.'
  flows:
  - authorizationUrl: https://recolorthepast.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.recolorthepast.com/oauth/token
  name: oauth2
  source: openapi/recolorthepast-com-openapi.json
scope_count: 2
scope_names:
- billing
- photos
scopes:
- description: Read existing purchases and invoices; general MCP clients can create checkout and billing-portal links (the user completes payment)
  flows:
  - authorizationCode
  scope: billing
- description: Create, read, reprocess, cancel and organize the user's photos and processing history
  flows:
  - authorizationCode
  scope: photos
slug: recolorthepast-com-scopes
source_filename: recolorthepast-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/recolorthepast-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/recolorthepast-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://recolorthepast.com/oauth/authorize\n    tokenUrl: https://api.recolorthepast.com/oauth/token\n  description: 'OAuth 2.1 with PKCE (S256). Discovery: https://api.recolorthepast.com/.well-known/oauth-authorization-server;\n    dynamic client registration: https://api.recolorthepast.com/oauth/register.'\nscopes:\n- scope: billing\n  description: Read existing purchases and invoices; general MCP clients can create checkout\n    and billing-portal links (the user completes payment)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/recolorthepast-com-openapi.json\n- scope: photos\n  description: Create, read, reprocess, cancel and organize the user's photos and processing\n    history\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/recolorthepast-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/recolorthepast-com/scopes/recolorthepast-com-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Online Photo Service
- AI Image Editing
token_bound: false
token_urls:
- https://api.recolorthepast.com/oauth/token
---
