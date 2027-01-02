---
api_specs:
- filename: makerradar-io-account-api-openapi.yml
  format: yaml
  label: MakerRadar Account API
  slug: makerradar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-account-api-openapi.yml
- filename: makerradar-io-billing-api-openapi.yml
  format: yaml
  label: MakerRadar Billing API
  slug: makerradar-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-billing-api-openapi.yml
- filename: makerradar-io-blog-api-openapi.yml
  format: yaml
  label: MakerRadar Blog API
  slug: makerradar-io-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-blog-api-openapi.yml
- filename: makerradar-io-categories-api-openapi.yml
  format: yaml
  label: MakerRadar Categories API
  slug: makerradar-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-categories-api-openapi.yml
- filename: makerradar-io-collections-api-openapi.yml
  format: yaml
  label: MakerRadar Collections API
  slug: makerradar-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-collections-api-openapi.yml
- filename: makerradar-io-drafts-api-openapi.yml
  format: yaml
  label: MakerRadar Drafts API
  slug: makerradar-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-drafts-api-openapi.yml
- filename: makerradar-io-honors-api-openapi.yml
  format: yaml
  label: MakerRadar Honors API
  slug: makerradar-io-honors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-honors-api-openapi.yml
- filename: makerradar-io-launches-api-openapi.yml
  format: yaml
  label: MakerRadar Launches API
  slug: makerradar-io-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-launches-api-openapi.yml
- filename: makerradar-io-makers-api-openapi.yml
  format: yaml
  label: MakerRadar Makers API
  slug: makerradar-io-makers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-makers-api-openapi.yml
- filename: makerradar-io-products-api-openapi.yml
  format: yaml
  label: MakerRadar Products API
  slug: makerradar-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-products-api-openapi.yml
- filename: makerradar-io-reference-api-openapi.yml
  format: yaml
  label: MakerRadar Reference API
  slug: makerradar-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-reference-api-openapi.yml
- filename: makerradar-io-reports-api-openapi.yml
  format: yaml
  label: MakerRadar Reports API
  slug: makerradar-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-reports-api-openapi.yml
- filename: makerradar-io-taxonomy-api-openapi.yml
  format: yaml
  label: MakerRadar Taxonomy API
  slug: makerradar-io-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-taxonomy-api-openapi.yml
- filename: makerradar-io-tools-api-openapi.yml
  format: yaml
  label: MakerRadar Tools API
  slug: makerradar-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-tools-api-openapi.yml
authorization_urls: []
description: ''
docs: https://makerradar.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MakerRadar Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only an http bearer scheme; the scopes are documented for the OAuth 2.1 / connect-code agent token in auth.md.
oauth_evidence: true
overview: 'MakerRadar publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MakerRadar API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MakerRadar
provider_slug: makerradar-io
schemes: []
scope_count: 4
scope_names:
- listings:read
- listings:write
- launches:write
- billing:checkout
scopes:
- description: See your listings and where they stand.
  flows: []
  scope: listings:read
- description: Add listings and edit them (on a live listing, big changes wait for review).
  flows: []
  scope: listings:write
- description: Choose a launch week and send a listing for review.
  flows: []
  scope: launches:write
- description: Start checkouts for you to pay yourself, and see your orders.
  flows: []
  scope: billing:checkout
slug: makerradar-io-scopes
source_filename: makerradar-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://makerradar.io/auth.md\ndocs: https://makerradar.io/auth.md\nnote: The OpenAPI declares only an http bearer scheme; the scopes are documented for the OAuth 2.1 / connect-code\n  agent token in auth.md.\nscopes:\n- name: listings:read\n  description: See your listings and where they stand.\n- name: listings:write\n  description: Add listings and edit them (on a live listing, big changes wait for review).\n- name: launches:write\n  description: Choose a launch week and send a listing for review.\n- name: billing:checkout\n  description: Start checkouts for you to pay yourself, and see your orders.\n"
source_yaml_url: https://artifacts.apis.io/makerradar-io/scopes/makerradar-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Product Launches
- Startup Directory
- Software-as-a-Service
- Developer Tools
- Community
- MCP
token_bound: false
token_urls: []
---
