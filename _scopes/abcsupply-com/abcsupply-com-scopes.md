---
api_specs:
- filename: abcsupply-com-openapi-generated.yml
  format: yaml
  label: ABC Supply Partner API
  slug: abcsupply-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abcsupply-com/openapi/_ae-authored/abcsupply-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://apidocs.abcsupply.com/authorization-methods/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ABC Supply Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ABC Supply publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ABC Supply API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ABC Supply
provider_slug: abcsupply-com
schemes: []
scope_count: 9
scope_names:
- location.read
- product.read
- account.read
- pricing.read
- order.read
- order.write
- notification.read
- notification.write
- offline_access
scopes:
- description: Allows access to Location API
  flows: []
  scope: location.read
- description: Allows access to Product API
  flows: []
  scope: product.read
- description: Allows access to Account API
  flows: []
  scope: account.read
- description: Allows access to Pricing API
  flows: []
  scope: pricing.read
- description: Allows read-access to the Order API for orders placed through the integration
  flows: []
  scope: order.read
- description: Allows write-access to Order API for placing orders
  flows: []
  scope: order.write
- description: Allows read-access for Notification API
  flows: []
  scope: notification.read
- description: Allows write-access for Notification API
  flows: []
  scope: notification.write
- description: Allows Refresh Token to be sent back by the token endpoint
  flows: []
  scope: offline_access
slug: abcsupply-com-scopes
source_filename: abcsupply-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://apidocs.abcsupply.com/authorization-methods/\ndocs: https://apidocs.abcsupply.com/authorization-methods/\nauthorization_server:\n  production: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357\n  sandbox: https://sandbox.auth.partners.abcsupply.com/oauth2/aus1vp07knpuqf6Xz0h8\n  metadata: https://auth.partners.abcsupply.com/oauth2/ausvvp0xuwGKLenYy357/.well-known/oauth-authorization-server\nscopes:\n- name: location.read\n  description: Allows access to Location API\n- name: product.read\n  description: Allows access to Product API\n- name: account.read\n  description: Allows access to Account API\n- name: pricing.read\n  description: Allows access to Pricing API\n- name: order.read\n  description: Allows read-access to the Order API for orders placed through the integration\n- name: order.write\n  description: Allows write-access to Order API for placing orders\n- name: notification.read\n  description:\
  \ Allows read-access for Notification API\n- name: notification.write\n  description: Allows write-access for Notification API\n- name: offline_access\n  description: Allows Refresh Token to be sent back by the token endpoint\ngrant_scopes:\n  third_party_aggregator_client_credentials: [location.read, product.read, notification.read, notification.write]\n  third_party_aggregator_auth_code: [account.read, product.read, pricing.read, order.read, order.write, location.read, notification.read, notification.write, offline_access]\n  note: Scope availability by grant per https://apidocs.abcsupply.com/third-party-aggregator-integration-track/\n"
source_yaml_url: https://artifacts.apis.io/abcsupply-com/scopes/abcsupply-com-scopes.yml
summary_line: 9 scopes
tags:
- Roofing
- Siding
- Building Materials
- Renewable Energy
- Distribution
- Ordering
- Pricing
- Product Catalog
- Webhooks
- Invoices
- B2B
token_bound: false
token_urls: []
---
