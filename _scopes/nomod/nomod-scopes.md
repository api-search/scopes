---
api_specs:
- filename: nomod-openapi-generated.yml
  format: yaml
  label: Nomod API
  slug: nomod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomod/openapi/_ae-authored/nomod-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: none
name: Nomod Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: false
overview: 'No OAuth 2.0 scopes were found for Nomod, and nothing on record shows it using OAuth 2.0: no flow, authorization server or token endpoint appears in its published security definitions or documentation.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nomod
provider_slug: nomod
schemes: []
scope_count: 0
scope_names: []
scopes: []
slug: nomod-scopes
source_filename: nomod-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: https://nomod.com/docs/api-reference/authentication\nscopes: []\nnotes:\n- Nomod's REST API uses a single-scope X-API-KEY header credential. The\n  key is bound at creation time to one of three product scopes - \"Nomod\n  API\", \"Nomod Hosted Checkout\", or both - chosen in the Dashboard\n  (Settings > Tools & customisations > Apps & APIs > Nomod); these are\n  product-surface flags, not OAuth scopes, and the public docs do not\n  expose them as a grantable scope registry.\n- Nomod MCP exposes three permission groups on its browser approval page -\n  \"View\", \"Create, edit and delete\", \"Manage team\"\n  (https://nomod.com/docs/nomod-mcp/overview). These are consent-screen\n  scopes, not REST API OAuth scopes, and are therefore recorded here as\n  context only. The REST OpenAPI declares no oauth2 security scheme, so\n  derive-oauth-scopes.py produced no output and this file is kept as an\n  honest absence.\n"
source_yaml_url: https://artifacts.apis.io/nomod/scopes/nomod-scopes.yml
summary_line: no OAuth scopes found
tags:
- Payments
- Point-of-Sale
- Payment Links
- Invoicing
- Hosted Checkout
- Tap to Pay
- Webhook
- Small Business
- United Arab Emirates
- Fintech
token_bound: false
token_urls: []
---
