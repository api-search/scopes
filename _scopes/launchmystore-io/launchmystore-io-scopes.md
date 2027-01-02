---
api_specs:
- filename: launchmystore-io-openapi-generated.yml
  format: yaml
  label: LaunchMyStore Admin REST API
  slug: launchmystore-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/launchmystore-io/openapi/_ae-authored/launchmystore-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.launchmystore.io/api-reference/oauth/scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: LaunchMyStore Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LaunchMyStore publishes 39 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LaunchMyStore API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LaunchMyStore
provider_slug: launchmystore-io
schemes: []
scope_count: 39
scope_names:
- read_shop
- write_shop
- read_products
- write_products
- read_collections
- write_collections
- read_orders
- write_orders
- read_fulfillments
- write_fulfillments
- read_customers
- write_customers
- read_inventory
- write_inventory
- read_metafields
- write_metafields
- read_discounts
- write_discounts
- read_content
- write_content
- read_shipping
- write_shipping
- read_locations
- read_gift_cards
- write_gift_cards
- read_themes
- write_themes
- read_files
- write_files
- read_billing
- write_billing
- read_analytics
- read_settings
- write_settings
- read_marketing
- write_marketing
- read_email_templates
- write_email_templates
- send_emails
scopes:
- description: View shop information
  flows: []
  scope: read_shop
- description: '*Reserved.* There is no write-shop endpoint on the app API (only `GET shop.json`, gated by `read_shop`). Still accepted by `POST /api/v1/webhooks.json` for apps built when that endpoint required it, but events are only delivered for topics whose read scope the installation holds.'
  flows: []
  scope: write_shop
- description: View products and variants
  flows: []
  scope: read_products
- description: Create, update, and delete products
  flows: []
  scope: write_products
- description: '*Reserved — currently unused.* Collection read endpoints are gated by `read_products`, not this scope.'
  flows: []
  scope: read_collections
- description: '*Reserved — currently unused.* Collection write endpoints are gated by `write_products`, not this scope.'
  flows: []
  scope: write_collections
- description: View orders, transactions, refunds, and fulfillments
  flows: []
  scope: read_orders
- description: Create, update, cancel orders and manage fulfillments
  flows: []
  scope: write_orders
- description: '*Reserved — currently unused.* Fulfillment read endpoints are gated by `read_orders`.'
  flows: []
  scope: read_fulfillments
- description: '*Reserved — currently unused.* Fulfillment write endpoints are gated by `write_orders`.'
  flows: []
  scope: write_fulfillments
- description: View customers and their addresses
  flows: []
  scope: read_customers
- description: Create, update, and delete customers
  flows: []
  scope: write_customers
- description: View inventory levels
  flows: []
  scope: read_inventory
- description: Adjust inventory levels
  flows: []
  scope: write_inventory
- description: View metafields on resources
  flows: []
  scope: read_metafields
- description: Create, update, and delete metafields
  flows: []
  scope: write_metafields
- description: View discount codes and price rules
  flows: []
  scope: read_discounts
- description: Create, update, and delete discount codes
  flows: []
  scope: write_discounts
- description: View blog posts, articles, and pages
  flows: []
  scope: read_content
- description: Create, update, and delete blog content
  flows: []
  scope: write_content
- description: View shipping zones and rates
  flows: []
  scope: read_shipping
- description: Create, update, and delete shipping configuration
  flows: []
  scope: write_shipping
- description: View store locations (warehouses, pickup points and their hours) — locations
  flows: []
  scope: read_locations
- description: View gift cards
  flows: []
  scope: read_gift_cards
- description: Create, update, and disable gift cards
  flows: []
  scope: write_gift_cards
- description: View installed themes and theme files
  flows: []
  scope: read_themes
- description: Upload and modify theme files
  flows: []
  scope: write_themes
- description: View files in the store's asset library (`GET /api/v1/files.json`)
  flows: []
  scope: read_files
- description: Upload and delete files in the store's asset library
  flows: []
  scope: write_files
- description: View the store's billing summary, subscriptions and invoices, and this app's usage
  flows: []
  scope: read_billing
- description: Record usage charges and change the usage cap
  flows: []
  scope: write_billing
- description: View store analytics, reports, and dashboards
  flows: []
  scope: read_analytics
- description: View store settings (shipping, payments, taxes)
  flows: []
  scope: read_settings
- description: Modify store settings
  flows: []
  scope: write_settings
- description: '*Reserved — currently unused.* No marketing endpoints are exposed on the app API.'
  flows: []
  scope: read_marketing
- description: '*Reserved — currently unused.*'
  flows: []
  scope: write_marketing
- description: View transactional email templates
  flows: []
  scope: read_email_templates
- description: Create and modify transactional email templates
  flows: []
  scope: write_email_templates
- description: Send a transactional email as the merchant (`POST /api/v1/emails/send.json`); the platform picks the transport, so your app never handles the merchant's mail credentials
  flows: []
  scope: send_emails
slug: launchmystore-io-scopes
source_filename: launchmystore-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: LaunchMyStore OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.launchmystore.io/api-reference/oauth/scopes\ndocs: https://docs.launchmystore.io/api-reference/oauth/scopes\nauthorization_endpoint_note: Apps receive the authorization code through the managed install handoff to the app /auth endpoint;\n  scopes are declared in the app manifest.\nmcp_scopes:\n- name: mcp\n  description: Scope advertised by the MCP protected-resource metadata\n  source: https://api.launchmystore.io/.well-known/oauth-protected-resource\nscopes:\n- name: read_shop\n  description: View shop information\n- name: write_shop\n  description: '*Reserved.* There is no write-shop endpoint on the app API (only `GET shop.json`, gated by `read_shop`). Still\n    accepted by `POST /api/v1/webhooks.json` for apps built when that endpoint required it, but events are only delivered\n    for topics whose read scope the installation holds.'\n  reserved: true\n- name: read_products\n\
  \  description: View products and variants\n- name: write_products\n  description: Create, update, and delete products\n- name: read_collections\n  description: '*Reserved — currently unused.* Collection read endpoints are gated by `read_products`, not this scope.'\n  reserved: true\n- name: write_collections\n  description: '*Reserved — currently unused.* Collection write endpoints are gated by `write_products`, not this scope.'\n  reserved: true\n- name: read_orders\n  description: View orders, transactions, refunds, and fulfillments\n- name: write_orders\n  description: Create, update, cancel orders and manage fulfillments\n- name: read_fulfillments\n  description: '*Reserved — currently unused.* Fulfillment read endpoints are gated by `read_orders`.'\n  reserved: true\n- name: write_fulfillments\n  description: '*Reserved — currently unused.* Fulfillment write endpoints are gated by `write_orders`.'\n  reserved: true\n- name: read_customers\n  description: View customers and their\
  \ addresses\n- name: write_customers\n  description: Create, update, and delete customers\n- name: read_inventory\n  description: View inventory levels\n- name: write_inventory\n  description: Adjust inventory levels\n- name: read_metafields\n  description: View metafields on resources\n- name: write_metafields\n  description: Create, update, and delete metafields\n- name: read_discounts\n  description: View discount codes and price rules\n- name: write_discounts\n  description: Create, update, and delete discount codes\n- name: read_content\n  description: View blog posts, articles, and pages\n- name: write_content\n  description: Create, update, and delete blog content\n- name: read_shipping\n  description: View shipping zones and rates\n- name: write_shipping\n  description: Create, update, and delete shipping configuration\n- name: read_locations\n  description: View store locations (warehouses, pickup points and their hours) — locations\n- name: read_gift_cards\n  description: View\
  \ gift cards\n- name: write_gift_cards\n  description: Create, update, and disable gift cards\n- name: read_themes\n  description: View installed themes and theme files\n- name: write_themes\n  description: Upload and modify theme files\n- name: read_files\n  description: View files in the store's asset library (`GET /api/v1/files.json`)\n- name: write_files\n  description: Upload and delete files in the store's asset library\n- name: read_billing\n  description: View the store's billing summary, subscriptions and invoices, and this app's usage\n- name: write_billing\n  description: Record usage charges and change the usage cap\n- name: read_analytics\n  description: View store analytics, reports, and dashboards\n- name: read_settings\n  description: View store settings (shipping, payments, taxes)\n- name: write_settings\n  description: Modify store settings\n- name: read_marketing\n  description: '*Reserved — currently unused.* No marketing endpoints are exposed on the app API.'\n  reserved:\
  \ true\n- name: write_marketing\n  description: '*Reserved — currently unused.*'\n  reserved: true\n- name: read_email_templates\n  description: View transactional email templates\n- name: write_email_templates\n  description: Create and modify transactional email templates\n- name: send_emails\n  description: Send a transactional email as the merchant (`POST /api/v1/emails/send.json`); the platform picks the transport,\n    so your app never handles the merchant's mail credentials\n"
source_yaml_url: https://artifacts.apis.io/launchmystore-io/scopes/launchmystore-io-scopes.yml
summary_line: 39 scopes
tags:
- Company
- E-Commerce
- Online Store
- Commerce Platform
- Webhook
- MCP
- App Platform
- Storefront
token_bound: false
token_urls: []
---
