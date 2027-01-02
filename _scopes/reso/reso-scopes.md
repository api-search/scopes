---
api_specs:
- filename: reso-entityevent-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Entityevent API
  slug: reso-entityevent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-entityevent-api-openapi.yml
- filename: reso-lookup-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Lookup API
  slug: reso-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-lookup-api-openapi.yml
- filename: reso-member-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Member API
  slug: reso-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-member-api-openapi.yml
- filename: reso-property-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Property API
  slug: reso-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-property-api-openapi.yml
- filename: reso-resourcenotfound-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Resourcenotfound API
  slug: reso-resourcenotfound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-resourcenotfound-api-openapi.yml
- filename: reso-rules-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Rules API
  slug: reso-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-rules-api-openapi.yml
- filename: reso-webhooks-api-openapi.yml
  format: yaml
  label: RESO (Real Estate Standards Organization) Webhooks API
  slug: reso-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reso/openapi/reso-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: RESO (Real Estate Standards Organization) Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'RESO (Real Estate Standards Organization) uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from Provider-specific - each MLS publishes its own token endpoint. RESO defines no central one..


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RESO (Real Estate Standards Organization)
provider_slug: reso
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: Provider-specific - each MLS publishes its own token endpoint. RESO defines no central one.
  name: OAuth2_Client_Credentials
  source: openapi/reso-openapi-generated.yml
scope_count: 0
scope_names: []
scopes: []
slug: reso-scopes
source_filename: reso-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: none\nsource: openapi/reso-openapi-generated.yml\nschemes:\n- name: OAuth2_Client_Credentials\n  source: openapi/reso-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: Provider-specific - each MLS publishes its own token endpoint. RESO defines no\n      central one.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/reso/scopes/reso-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Real Estate
- United States
- RESO
- MLS
- Property Listings
- Data Standards
- OData
- Industry Body
- IDX
- PropTech
token_bound: false
token_urls:
- Provider-specific - each MLS publishes its own token endpoint. RESO defines no central one.
---
