---
api_specs:
- filename: quantumatlas-xyz-a2a-api-openapi.yml
  format: yaml
  label: Quantum Atlas A2a API
  slug: quantumatlas-xyz-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-a2a-api-openapi.yml
- filename: quantumatlas-xyz-bazaar-api-openapi.yml
  format: yaml
  label: Quantum Atlas Bazaar API
  slug: quantumatlas-xyz-bazaar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-bazaar-api-openapi.yml
- filename: quantumatlas-xyz-catalog-api-openapi.yml
  format: yaml
  label: Quantum Atlas Catalog API
  slug: quantumatlas-xyz-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-catalog-api-openapi.yml
- filename: quantumatlas-xyz-collab-api-openapi.yml
  format: yaml
  label: Quantum Atlas Collab API
  slug: quantumatlas-xyz-collab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-collab-api-openapi.yml
- filename: quantumatlas-xyz-embed-api-openapi.yml
  format: yaml
  label: Quantum Atlas Embed API
  slug: quantumatlas-xyz-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-embed-api-openapi.yml
- filename: quantumatlas-xyz-exchange-api-openapi.yml
  format: yaml
  label: Quantum Atlas Exchange API
  slug: quantumatlas-xyz-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-exchange-api-openapi.yml
- filename: quantumatlas-xyz-food-api-openapi.yml
  format: yaml
  label: Quantum Atlas Food API
  slug: quantumatlas-xyz-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-food-api-openapi.yml
- filename: quantumatlas-xyz-free-reference-api-openapi.yml
  format: yaml
  label: Quantum Atlas Free Reference API
  slug: quantumatlas-xyz-free-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-free-reference-api-openapi.yml
- filename: quantumatlas-xyz-mcp-api-openapi.yml
  format: yaml
  label: Quantum Atlas MCP API
  slug: quantumatlas-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-mcp-api-openapi.yml
- filename: quantumatlas-xyz-ocean-city-api-openapi.yml
  format: yaml
  label: Quantum Atlas Ocean City API
  slug: quantumatlas-xyz-ocean-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-ocean-city-api-openapi.yml
- filename: quantumatlas-xyz-optical-api-openapi.yml
  format: yaml
  label: Quantum Atlas Optical API
  slug: quantumatlas-xyz-optical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-optical-api-openapi.yml
- filename: quantumatlas-xyz-provenance-api-openapi.yml
  format: yaml
  label: Quantum Atlas Provenance API
  slug: quantumatlas-xyz-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-provenance-api-openapi.yml
- filename: quantumatlas-xyz-retail-api-openapi.yml
  format: yaml
  label: Quantum Atlas Retail API
  slug: quantumatlas-xyz-retail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-retail-api-openapi.yml
- filename: quantumatlas-xyz-tools-api-openapi.yml
  format: yaml
  label: Quantum Atlas Tools API
  slug: quantumatlas-xyz-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-tools-api-openapi.yml
- filename: quantumatlas-xyz-ucp-api-openapi.yml
  format: yaml
  label: Quantum Atlas Ucp API
  slug: quantumatlas-xyz-ucp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-ucp-api-openapi.yml
- filename: quantumatlas-xyz-x402-api-openapi.yml
  format: yaml
  label: Quantum Atlas X402 API
  slug: quantumatlas-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-x402-api-openapi.yml
- filename: quantumatlas-xyz-x402-paid-api-openapi.yml
  format: yaml
  label: Quantum Atlas X402 Paid API
  slug: quantumatlas-xyz-x402-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-x402-paid-api-openapi.yml
authorization_urls:
- https://x402.quantumatlas.xyz/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Quantum Atlas Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Quantum Atlas publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Quantum Atlas API on a user''s behalf.


  Tokens are issued from https://x402.quantumatlas.xyz/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Quantum Atlas
provider_slug: quantumatlas-xyz
schemes:
- description: OAuth 2.1 delegated spend-key authorization with PKCE S256 and dynamic client registration.
  flows:
  - authorizationUrl: https://x402.quantumatlas.xyz/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://x402.quantumatlas.xyz/oauth/token
  name: OAuth2
  source: openapi/quantumatlas-xyz-openapi.yml
scope_count: 2
scope_names:
- x402:execute
- x402:read
scopes:
- description: Execute paid capabilities within delegated spend limits
  flows:
  - authorizationCode
  scope: x402:execute
- description: Read account balance, capabilities, and free attributed lookups
  flows:
  - authorizationCode
  scope: x402:read
slug: quantumatlas-xyz-scopes
source_filename: quantumatlas-xyz-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/quantumatlas-xyz-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/quantumatlas-xyz-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://x402.quantumatlas.xyz/oauth/authorize\n    tokenUrl: https://x402.quantumatlas.xyz/oauth/token\n  description: OAuth 2.1 delegated spend-key authorization with PKCE S256 and dynamic client\n    registration.\nscopes:\n- scope: x402:execute\n  description: Execute paid capabilities within delegated spend limits\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/quantumatlas-xyz-openapi.yml\n- scope: x402:read\n  description: Read account balance, capabilities, and free attributed lookups\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/quantumatlas-xyz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/quantumatlas-xyz/scopes/quantumatlas-xyz-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- AI
- Commerce
- Media
- Spaces
- Intelligent eyewear
- Business tools
token_bound: false
token_urls:
- https://x402.quantumatlas.xyz/oauth/token
---
