---
api_specs:
- filename: traqocontainer-com-account-api-openapi.yml
  format: yaml
  label: Traqo Ocean Account API
  slug: traqocontainer-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-account-api-openapi.yml
- filename: traqocontainer-com-carriers-api-openapi.yml
  format: yaml
  label: Traqo Ocean Carriers API
  slug: traqocontainer-com-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-carriers-api-openapi.yml
- filename: traqocontainer-com-container-api-openapi.yml
  format: yaml
  label: Traqo Ocean Container API
  slug: traqocontainer-com-container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-container-api-openapi.yml
- filename: traqocontainer-com-disruptions-api-openapi.yml
  format: yaml
  label: Traqo Ocean Disruptions API
  slug: traqocontainer-com-disruptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-disruptions-api-openapi.yml
- filename: traqocontainer-com-history-api-openapi.yml
  format: yaml
  label: Traqo Ocean History API
  slug: traqocontainer-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-history-api-openapi.yml
- filename: traqocontainer-com-info-api-openapi.yml
  format: yaml
  label: Traqo Ocean Info API
  slug: traqocontainer-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-info-api-openapi.yml
- filename: traqocontainer-com-oauth2-api-openapi.yml
  format: yaml
  label: Traqo Ocean Oauth2 API
  slug: traqocontainer-com-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-oauth2-api-openapi.yml
- filename: traqocontainer-com-ocean-api-openapi.yml
  format: yaml
  label: Traqo Ocean Ocean API
  slug: traqocontainer-com-ocean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-ocean-api-openapi.yml
- filename: traqocontainer-com-ports-api-openapi.yml
  format: yaml
  label: Traqo Ocean Ports API
  slug: traqocontainer-com-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-ports-api-openapi.yml
- filename: traqocontainer-com-references-api-openapi.yml
  format: yaml
  label: Traqo Ocean References API
  slug: traqocontainer-com-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-references-api-openapi.yml
- filename: traqocontainer-com-route-api-openapi.yml
  format: yaml
  label: Traqo Ocean Route API
  slug: traqocontainer-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-route-api-openapi.yml
- filename: traqocontainer-com-sharing-api-openapi.yml
  format: yaml
  label: Traqo Ocean Sharing API
  slug: traqocontainer-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-sharing-api-openapi.yml
- filename: traqocontainer-com-shipments-api-openapi.yml
  format: yaml
  label: Traqo Ocean Shipments API
  slug: traqocontainer-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-shipments-api-openapi.yml
- filename: traqocontainer-com-vessels-api-openapi.yml
  format: yaml
  label: Traqo Ocean Vessels API
  slug: traqocontainer-com-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-vessels-api-openapi.yml
- filename: traqocontainer-com-voyages-api-openapi.yml
  format: yaml
  label: Traqo Ocean Voyages API
  slug: traqocontainer-com-voyages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-voyages-api-openapi.yml
- filename: traqocontainer-com-reference-api-openapi.yml
  format: yaml
  label: Traqo Ocean Reference API
  slug: traqocontainer-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-reference-api-openapi.yml
- filename: traqocontainer-com-tracking-api-openapi.yml
  format: yaml
  label: Traqo Ocean Tracking API
  slug: traqocontainer-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traqocontainer-com/openapi/traqocontainer-com-tracking-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Traqo Ocean Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Traqo Ocean uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://traqocontainer.com/api/project44/api/v4/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Traqo Ocean
provider_slug: traqocontainer-com
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://traqocontainer.com/api/project44/api/v4/oauth2/token
  name: oAuth2
  source: openapi/traqocontainer-com-project44-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: traqocontainer-com-scopes
source_filename: traqocontainer-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/traqocontainer-com-project44-openapi.yml\nschemes:\n- name: oAuth2\n  source: openapi/traqocontainer-com-project44-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://traqocontainer.com/api/project44/api/v4/oauth2/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/traqocontainer-com/scopes/traqocontainer-com-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Container Tracking
- Ocean Freight
- Logistics
- Shipping
- Bill of Lading
- Supply Chain Visibility
- Webhook
token_bound: false
token_urls:
- https://traqocontainer.com/api/project44/api/v4/oauth2/token
---
