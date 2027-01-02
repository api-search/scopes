---
api_specs:
- filename: skeepers-brand-reviews-api-openapi.yml
  format: yaml
  label: Skeepers Brand Reviews API
  slug: skeepers-brand-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-brand-reviews-api-openapi.yml
- filename: skeepers-product-reviews-api-openapi.yml
  format: yaml
  label: Skeepers Product Reviews API
  slug: skeepers-product-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-product-reviews-api-openapi.yml
- filename: skeepers-purchase-events-api-openapi.yml
  format: yaml
  label: Skeepers Purchase Events API
  slug: skeepers-purchase-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-purchase-events-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developers.skeepers.io/verified-reviews
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Skeepers Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Skeepers publishes 5 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Skeepers API on a user''s behalf.


  Tokens are issued from https://auth.skeepers.io/realms/skeepers/protocol/openid-connect/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Skeepers
provider_slug: skeepers
schemes:
- description: OAuth2.0 authentication using client credentials flow. You can find your client_id and client_secret in your backoffice under "Reviews collection > Configuration > API".
  flows:
  - flow: clientCredentials
    tokenUrl: https://auth.skeepers.io/realms/skeepers/protocol/openid-connect/token
  name: SkeepersAuth
  source: openapi/skeepers-verified-reviews-api-openapi.yml
scope_count: 5
scope_names:
- verified-reviews.published.admin
- verified-reviews.published.read
- verified-reviews.published.write
- verified-reviews.purchase-events.admin
- verified-reviews.purchase-events.write
scopes:
- description: Full administration access to published resources.
  flows:
  - clientCredentials
  scope: verified-reviews.published.admin
- description: Read published resources.
  flows:
  - clientCredentials
  scope: verified-reviews.published.read
- description: Write published resources.
  flows:
  - clientCredentials
  scope: verified-reviews.published.write
- description: Full administration access to purchase events resources.
  flows:
  - clientCredentials
  scope: verified-reviews.purchase-events.admin
- description: Write purchase events resources.
  flows:
  - clientCredentials
  scope: verified-reviews.purchase-events.write
slug: skeepers-scopes
source_filename: skeepers-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.skeepers.io/verified-reviews\nschemes:\n- name: SkeepersAuth\n  source: openapi/skeepers-verified-reviews-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.skeepers.io/realms/skeepers/protocol/openid-connect/token\n  description: OAuth2.0 authentication using client credentials flow. You can find\n    your client_id and client_secret in your backoffice under \"Reviews collection\n    > Configuration > API\".\nscopes:\n- scope: verified-reviews.published.admin\n  description: Full administration access to published resources.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/skeepers-verified-reviews-api-openapi.yml\n- scope: verified-reviews.published.read\n  description: Read published resources.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/skeepers-verified-reviews-api-openapi.yml\n- scope: verified-reviews.published.write\n  description: Write published\
  \ resources.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/skeepers-verified-reviews-api-openapi.yml\n- scope: verified-reviews.purchase-events.admin\n  description: Full administration access to purchase events resources.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/skeepers-verified-reviews-api-openapi.yml\n- scope: verified-reviews.purchase-events.write\n  description: Write purchase events resources.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/skeepers-verified-reviews-api-openapi.yml\ndocs: https://developers.skeepers.io/verified-reviews\noperation_scopes:\n  getProduct|getProductReviews|getProductRatings|getBrandReviews|getBrandRatings: one\n    of verified-reviews.published.read, verified-reviews.published.write, verified-reviews.published.admin\n  postPurchaseEvents: one of verified-reviews.purchase-events.write, verified-reviews.purchase-events.admin\n"
source_yaml_url: https://artifacts.apis.io/skeepers/scopes/skeepers-scopes.yml
summary_line: 5 scopes · clientCredentials
tags:
- Company
- User Generated Content
- Ratings and Reviews
- Influencer Marketing
- Creator Marketing
- Brand Communities
- Marketing
- E-Commerce
token_bound: false
token_urls:
- https://auth.skeepers.io/realms/skeepers/protocol/openid-connect/token
---
