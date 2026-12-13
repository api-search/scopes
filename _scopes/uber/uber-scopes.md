---
api_specs:
- filename: uber-codes-api-openapi.yml
  format: yaml
  label: Uber Codes API
  slug: uber-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-codes-api-openapi.yml
- filename: uber-deliveries-api-openapi.yml
  format: yaml
  label: Uber Deliveries API
  slug: uber-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-deliveries-api-openapi.yml
- filename: uber-estimates-api-openapi.yml
  format: yaml
  label: Uber Estimates API
  slug: uber-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-estimates-api-openapi.yml
- filename: uber-locations-api-openapi.yml
  format: yaml
  label: Uber Locations API
  slug: uber-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-locations-api-openapi.yml
- filename: uber-menus-api-openapi.yml
  format: yaml
  label: Uber Menus API
  slug: uber-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-menus-api-openapi.yml
- filename: uber-orders-api-openapi.yml
  format: yaml
  label: Uber Orders API
  slug: uber-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-orders-api-openapi.yml
- filename: uber-organizations-api-openapi.yml
  format: yaml
  label: Uber Organizations API
  slug: uber-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-organizations-api-openapi.yml
- filename: uber-partners-api-openapi.yml
  format: yaml
  label: Uber Partners API
  slug: uber-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-partners-api-openapi.yml
- filename: uber-places-api-openapi.yml
  format: yaml
  label: Uber Places API
  slug: uber-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-places-api-openapi.yml
- filename: uber-products-api-openapi.yml
  format: yaml
  label: Uber Products API
  slug: uber-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-products-api-openapi.yml
- filename: uber-programs-api-openapi.yml
  format: yaml
  label: Uber Programs API
  slug: uber-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-programs-api-openapi.yml
- filename: uber-redemption-api-openapi.yml
  format: yaml
  label: Uber Redemption API
  slug: uber-redemption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-redemption-api-openapi.yml
- filename: uber-refunds-api-openapi.yml
  format: yaml
  label: Uber Refunds API
  slug: uber-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-refunds-api-openapi.yml
- filename: uber-reporting-api-openapi.yml
  format: yaml
  label: Uber Reporting API
  slug: uber-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-reporting-api-openapi.yml
- filename: uber-requests-api-openapi.yml
  format: yaml
  label: Uber Requests API
  slug: uber-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-requests-api-openapi.yml
- filename: uber-riders-api-openapi.yml
  format: yaml
  label: Uber Riders API
  slug: uber-riders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-riders-api-openapi.yml
- filename: uber-stores-api-openapi.yml
  format: yaml
  label: Uber Stores API
  slug: uber-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-stores-api-openapi.yml
- filename: uber-templates-api-openapi.yml
  format: yaml
  label: Uber Templates API
  slug: uber-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-templates-api-openapi.yml
- filename: uber-trips-api-openapi.yml
  format: yaml
  label: Uber Trips API
  slug: uber-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uber/openapi/uber-trips-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developer.uber.com/docs/riders/guides/scopes
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Uber Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Uber publishes 14 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Uber API on a user''s behalf.


  Tokens are issued from https://auth.uber.com/oauth/v2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Uber
provider_slug: uber
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://auth.uber.com/oauth/v2/token
  name: direct_auth
  source: openapi/uber-direct-deliveries-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://auth.uber.com/oauth/v2/token
  name: direct_auth
  source: openapi/uber-direct-organizations-openapi.yml
scope_count: 14
scope_names:
- direct.organizations
- eats.deliveries
- profile
- history
- history_lite
- offline_access
- places
- request
- request_receipt
- all_trips
- eats.store
- eats.order
- eats.store.status.notification
- business.receipts
scopes:
- description: Unique scope for Uber Direct Organizations
  flows:
  - clientCredentials
  scope: direct.organizations
- description: Unique scope for Uber Direct deliveries
  flows:
  - clientCredentials
  scope: eats.deliveries
- description: Access the basic profile information on a user’s Uber account including their first name, email address, and profile picture.
  flows:
  - authorizationCode
  scope: profile
- description: Pull trip data including times, product type, and city information of a user’s historical pickups and drop-offs.
  flows:
  - authorizationCode
  scope: history
- description: Same as history but without city information.
  flows:
  - authorizationCode
  scope: history_lite
- description: Provides the ability to refresh tokens for offline use.
  flows:
  - authorizationCode
  scope: offline_access
- description: Access to get and update your saved places. This includes your home and work addresses if you have saved them with Uber.
  flows:
  - authorizationCode
  scope: places
- description: Make requests for Uber Products on behalf of users.
  flows:
  - authorizationCode
  scope: request
- description: Get receipt details for Requests made by application. Only granted to apps that request Uber rides directly and show receipts as part of the trip lifecycle.
  flows:
  - authorizationCode
  scope: request_receipt
- description: Access trip details about all future Uber trips. Including pickup, destination, and real-time location for all of your future rides.
  flows:
  - authorizationCode
  scope: all_trips
- description: Store, Menu endpoints of the Eats Marketplace API (client_credentials)
  flows:
  - clientCredentials
  scope: eats.store
- description: Order endpoints of the Eats Marketplace API (client_credentials)
  flows:
  - clientCredentials
  scope: eats.order
- description: Receive the store.status.changed webhook; must be whitelisted for your client ID
  flows:
  - clientCredentials
  scope: eats.store.status.notification
- description: Uber for Business Receipts API (from openapi/_original/uber-businesses-openapi.yml)
  flows:
  - clientCredentials
  scope: business.receipts
slug: uber-scopes
source_filename: uber-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: searched\nsource: openapi/uber-direct-deliveries-openapi.yml, openapi/uber-direct-organizations-openapi.yml, https://developer.uber.com/docs/riders/guides/scopes,\n  https://developer.uber.com/docs/eats/guides/authentication, https://developer.uber.com/docs/deliveries/guides/authentication\nschemes:\n- name: direct_auth\n  source: openapi/uber-direct-deliveries-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.uber.com/oauth/v2/token\n- name: direct_auth\n  source: openapi/uber-direct-organizations-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.uber.com/oauth/v2/token\nscopes:\n- scope: direct.organizations\n  description: Unique scope for Uber Direct Organizations\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/uber-direct-organizations-openapi.yml\n- scope: eats.deliveries\n  description: Unique scope for Uber Direct deliveries\n  flows:\n  - clientCredentials\n  sources:\n\
  \  - openapi/uber-direct-deliveries-openapi.yml\n- scope: profile\n  description: Access the basic profile information on a user’s Uber account including their first name, email address,\n    and profile picture.\n  type: General\n  api: Riders\n  flows:\n  - authorizationCode\n  sources:\n  - https://developer.uber.com/docs/riders/guides/scopes\n- scope: history\n  description: Pull trip data including times, product type, and city information of a user’s historical pickups\n    and drop-offs.\n  type: General\n  api: Riders\n  flows:\n  - authorizationCode\n  sources:\n  - https://developer.uber.com/docs/riders/guides/scopes\n- scope: history_lite\n  description: Same as history but without city information.\n  type: General\n  api: Riders\n  flows:\n  - authorizationCode\n  sources:\n  - https://developer.uber.com/docs/riders/guides/scopes\n- scope: offline_access\n  description: Provides the ability to refresh tokens for offline use.\n  type: General\n  api: Riders\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - https://developer.uber.com/docs/riders/guides/scopes\n- scope: places\n  description: Access to get and update your saved places. This includes your home and work addresses if you have\n    saved them with Uber.\n  type: General\n  api: Riders\n  flows:\n  - authorizationCode\n  sources:\n  - https://developer.uber.com/docs/riders/guides/scopes\n- scope: request\n  description: Make requests for Uber Products on behalf of users.\n  type: Privileged\n  api: Riders\n  flows:\n  - authorizationCode\n  sources:\n  - https://developer.uber.com/docs/riders/guides/scopes\n- scope: request_receipt\n  description: Get receipt details for Requests made by application. Only granted to apps that request Uber rides\n    directly and show receipts as part of the trip lifecycle.\n  type: Privileged\n  api: Riders\n  flows:\n  - authorizationCode\n  sources:\n  - https://developer.uber.com/docs/riders/guides/scopes\n- scope: all_trips\n  description: Access trip details about all future\
  \ Uber trips. Including pickup, destination, and real-time location\n    for all of your future rides.\n  type: Privileged\n  api: Riders\n  flows:\n  - authorizationCode\n  sources:\n  - https://developer.uber.com/docs/riders/guides/scopes\n- scope: eats.store\n  description: Store, Menu endpoints of the Eats Marketplace API (client_credentials)\n  type: App\n  api: Eats\n  flows:\n  - clientCredentials\n  sources:\n  - https://developer.uber.com/docs/eats/guides/authentication\n- scope: eats.order\n  description: Order endpoints of the Eats Marketplace API (client_credentials)\n  type: App\n  api: Eats\n  flows:\n  - clientCredentials\n  sources:\n  - https://developer.uber.com/docs/eats/guides/authentication\n- scope: eats.store.status.notification\n  description: Receive the store.status.changed webhook; must be whitelisted for your client ID\n  type: App\n  api: Eats\n  flows:\n  - clientCredentials\n  sources:\n  - https://developer.uber.com/docs/eats/guides/authentication\n- scope:\
  \ business.receipts\n  description: Uber for Business Receipts API (from openapi/_original/uber-businesses-openapi.yml)\n  type: App\n  api: Uber for Business\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/_original/uber-businesses-openapi.yml\ndocs: https://developer.uber.com/docs/riders/guides/scopes\nprivileged_scopes: 'request, request_receipt and all_trips are privileged: limited to the development team by default;\n  production use requires a Full Access request from the Developer Dashboard and a public privacy policy.'\nnotes: 'Scopes are declared per product. Direct: eats.deliveries (DaaS) and direct.organizations (Organizations\n  API). Eats Marketplace: space-separated scope list on the client_credentials token request. Riders: user-consented\n  scopes shown during the OAuth flow.'\n"
source_yaml_url: https://artifacts.apis.io/uber/scopes/uber-scopes.yml
summary_line: 14 scopes · clientCredentials
tags:
- Ride Hailing
- Taxis
- Transportation
- Food Delivery
- Delivery
- Logistics
- Mobility
- Grocery Delivery
- On-Demand Delivery
- Last Mile Delivery
- Consumer App
- E-Commerce
- Marketplace
- Latin America
- Chile
- Mexico
- Uber
- Uber Eats
- Retail
token_bound: false
token_urls:
- https://auth.uber.com/oauth/v2/token
---
