---
api_specs:
- filename: saasrfp-com-bids-api-openapi.yml
  format: yaml
  label: SaaS RFP Bids API
  slug: saasrfp-com-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-bids-api-openapi.yml
- filename: saasrfp-com-me-api-openapi.yml
  format: yaml
  label: SaaS RFP Me API
  slug: saasrfp-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-me-api-openapi.yml
- filename: saasrfp-com-products-api-openapi.yml
  format: yaml
  label: SaaS RFP Products API
  slug: saasrfp-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-products-api-openapi.yml
- filename: saasrfp-com-rfps-api-openapi.yml
  format: yaml
  label: SaaS RFP Rfps API
  slug: saasrfp-com-rfps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-rfps-api-openapi.yml
- filename: saasrfp-com-search-api-openapi.yml
  format: yaml
  label: SaaS RFP Search API
  slug: saasrfp-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-search-api-openapi.yml
- filename: saasrfp-com-vendors-api-openapi.yml
  format: yaml
  label: SaaS RFP Vendors API
  slug: saasrfp-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-vendors-api-openapi.yml
authorization_urls:
- https://saasrfp.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SaaS RFP Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SaaS RFP publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SaaS RFP API on a user''s behalf.


  Tokens are issued from https://saasrfp.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SaaS RFP
provider_slug: saasrfp-com
schemes:
- flows:
  - authorizationUrl: https://saasrfp.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://saasrfp.com/oauth/token
  name: oauth2
  source: openapi/saasrfp-com-openapi.json
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Read the signed-in account.
  flows:
  - authorizationCode
  scope: read
- description: Post RFPs and products, submit bids, and change statuses.
  flows:
  - authorizationCode
  scope: write
slug: saasrfp-com-scopes
source_filename: saasrfp-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/saasrfp-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/saasrfp-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://saasrfp.com/oauth/authorize\n    tokenUrl: https://saasrfp.com/oauth/token\nscopes:\n- scope: read\n  description: Read the signed-in account.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/saasrfp-com-openapi.json\n- scope: write\n  description: Post RFPs and products, submit bids, and change statuses.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/saasrfp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/saasrfp-com/scopes/saasrfp-com-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Software-as-a-Service
- Marketplace
- Procurement
- Pricing
- B2B
token_bound: false
token_urls:
- https://saasrfp.com/oauth/token
---
