---
api_specs:
- filename: semantic-visions-s-r-o-insights-entities-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Entities API
  slug: semantic-visions-s-r-o-insights-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-entities-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-entities-details-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Entities Details API
  slug: semantic-visions-s-r-o-insights-entities-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-entities-details-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-enumerations-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Enumerations API
  slug: semantic-visions-s-r-o-insights-enumerations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-enumerations-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-search-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Search API
  slug: semantic-visions-s-r-o-insights-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-search-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-projects-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Projects API
  slug: semantic-visions-s-r-o-watchlists-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-projects-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-requests-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Requests API
  slug: semantic-visions-s-r-o-watchlists-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-requests-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-results-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Results API
  slug: semantic-visions-s-r-o-watchlists-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-results-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- password
kind: oauth-scopes
layout: scope
method: none
name: Semantic Visions s.r.o Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Semantic Visions s.r.o uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://api.semantic-visions.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Semantic Visions s.r.o
provider_slug: semantic-visions-s-r-o
schemes:
- description: Sign in with your API username and password; the token is retrieved and used automatically.
  flows:
  - flow: password
    tokenUrl: https://api.semantic-visions.com/token
  name: OAuth2Password
  source: openapi/semantic-visions-s-r-o-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: semantic-visions-s-r-o-scopes
source_filename: semantic-visions-s-r-o-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: none\nsource: openapi/semantic-visions-s-r-o-openapi.yml\nschemes:\n- name: OAuth2Password\n  source: openapi/semantic-visions-s-r-o-openapi.yml\n  flows:\n  - flow: password\n    tokenUrl: https://api.semantic-visions.com/token\n  description: Sign in with your API username and password; the token is retrieved and used\n    automatically.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/semantic-visions-s-r-o/scopes/semantic-visions-s-r-o-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Risk Intelligence
- Open Source Intelligence
- Supply Chain Mapping
- AML/KYC
- Market Intelligence
- Compliance
token_bound: false
token_urls:
- https://api.semantic-visions.com/token
---
