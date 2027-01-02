---
api_specs:
- filename: makemark-io-billing-api-openapi.yml
  format: yaml
  label: Mark Billing API
  slug: makemark-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-billing-api-openapi.yml
- filename: makemark-io-capture-api-openapi.yml
  format: yaml
  label: Mark Capture API
  slug: makemark-io-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-capture-api-openapi.yml
- filename: makemark-io-checkout-api-openapi.yml
  format: yaml
  label: Mark Checkout API
  slug: makemark-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-checkout-api-openapi.yml
- filename: makemark-io-details-api-openapi.yml
  format: yaml
  label: Mark Details API
  slug: makemark-io-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-details-api-openapi.yml
- filename: makemark-io-events-api-openapi.yml
  format: yaml
  label: Mark Events API
  slug: makemark-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-events-api-openapi.yml
- filename: makemark-io-identities-api-openapi.yml
  format: yaml
  label: Mark Identities API
  slug: makemark-io-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-identities-api-openapi.yml
- filename: makemark-io-keys-api-openapi.yml
  format: yaml
  label: Mark Keys API
  slug: makemark-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-keys-api-openapi.yml
- filename: makemark-io-libraries-api-openapi.yml
  format: yaml
  label: Mark Libraries API
  slug: makemark-io-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-libraries-api-openapi.yml
- filename: makemark-io-offers-api-openapi.yml
  format: yaml
  label: Mark Offers API
  slug: makemark-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-offers-api-openapi.yml
- filename: makemark-io-orgs-api-openapi.yml
  format: yaml
  label: Mark Orgs API
  slug: makemark-io-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-orgs-api-openapi.yml
- filename: makemark-io-proof-api-openapi.yml
  format: yaml
  label: Mark Proof API
  slug: makemark-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-proof-api-openapi.yml
- filename: makemark-io-proofs-api-openapi.yml
  format: yaml
  label: Mark Proofs API
  slug: makemark-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-proofs-api-openapi.yml
- filename: makemark-io-releases-api-openapi.yml
  format: yaml
  label: Mark Releases API
  slug: makemark-io-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-releases-api-openapi.yml
- filename: makemark-io-search-api-openapi.yml
  format: yaml
  label: Mark Search API
  slug: makemark-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-search-api-openapi.yml
- filename: makemark-io-verify-api-openapi.yml
  format: yaml
  label: Mark Verify API
  slug: makemark-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-verify-api-openapi.yml
authorization_urls: []
description: ''
docs: https://makemark.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Mark Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Mark publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mark API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mark
provider_slug: makemark-io
schemes: []
scope_count: 3
scope_names:
- mark:read
- mark:write
- offline_access
scopes:
- description: Read access through MCP (named in docs; no further description published)
  flows: []
  scope: mark:read
- description: Write access through MCP (named in docs; no further description published)
  flows: []
  scope: mark:write
- description: Refresh tokens (rotate)
  flows: []
  scope: offline_access
slug: makemark-io-scopes
source_filename: makemark-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://makemark.io/llms-full.txt\ndocs: https://makemark.io/docs\napplies_to: MCP sign-in-first endpoint https://makemark.io/mcp/connect only; \"A token works only through MCP, never\n  on the REST API.\"\nauthorization_server: https://makemark.io/.well-known/oauth-authorization-server\nprotected_resource: https://makemark.io/.well-known/oauth-protected-resource/mcp/connect\nscopes:\n- name: mark:read\n  description: Read access through MCP (named in docs; no further description published)\n- name: mark:write\n  description: Write access through MCP (named in docs; no further description published)\n- name: offline_access\n  description: Refresh tokens (rotate)\n"
source_yaml_url: https://artifacts.apis.io/makemark-io/scopes/makemark-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Content Authenticity
- Timestamping
- Digital Signature
- Provenance
- Verification
- MCP
- AI Agents
token_bound: false
token_urls: []
---
