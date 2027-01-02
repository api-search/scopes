---
api_specs:
- filename: plandalf-com-affiliate-sales-api-openapi.yml
  format: yaml
  label: Plandalf Affiliate sales API
  slug: plandalf-com-affiliate-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-affiliate-sales-api-openapi.yml
- filename: plandalf-com-checkouts-api-openapi.yml
  format: yaml
  label: Plandalf Checkouts API
  slug: plandalf-com-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-checkouts-api-openapi.yml
- filename: plandalf-com-customers-api-openapi.yml
  format: yaml
  label: Plandalf Customers API
  slug: plandalf-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-customers-api-openapi.yml
- filename: plandalf-com-discounts-api-openapi.yml
  format: yaml
  label: Plandalf Discounts API
  slug: plandalf-com-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-discounts-api-openapi.yml
- filename: plandalf-com-links-api-openapi.yml
  format: yaml
  label: Plandalf Links API
  slug: plandalf-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-links-api-openapi.yml
- filename: plandalf-com-offers-api-openapi.yml
  format: yaml
  label: Plandalf Offers API
  slug: plandalf-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-offers-api-openapi.yml
- filename: plandalf-com-organization-api-openapi.yml
  format: yaml
  label: Plandalf Organization API
  slug: plandalf-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-organization-api-openapi.yml
- filename: plandalf-com-prices-api-openapi.yml
  format: yaml
  label: Plandalf Prices API
  slug: plandalf-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-prices-api-openapi.yml
- filename: plandalf-com-products-api-openapi.yml
  format: yaml
  label: Plandalf Products API
  slug: plandalf-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-products-api-openapi.yml
- filename: plandalf-com-site-connection-api-openapi.yml
  format: yaml
  label: Plandalf Site connection API
  slug: plandalf-com-site-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-site-connection-api-openapi.yml
- filename: plandalf-com-subscriptions-api-openapi.yml
  format: yaml
  label: Plandalf Subscriptions API
  slug: plandalf-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-subscriptions-api-openapi.yml
- filename: plandalf-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Plandalf Webhook endpoints API
  slug: plandalf-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-webhook-endpoints-api-openapi.yml
authorization_urls: []
description: 'Plandalf does not publish a public OAuth 2.0 authorization endpoint or a scopes table in its OpenAPI document (its securitySchemes are `bearer` HTTP and `api_key` query). It does publish two scoped-token patterns: an MCP OAuth flow requesting a single `mcp:use` scope, and a site-connection OAuth token (as issued to the WordPress plugin) whose scope is a fixed allow-list of endpoints described in prose. There is no public scopes catalog or app-registration page in the docs.'
docs: https://plandalf.com/docs/api/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Plandalf Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Plandalf uses a bearer token bound to 2 scopes when it is issued. This is not OAuth 2.0: there is no authorization server, token endpoint or consent flow. Each scope gates specific operations, and access outside the token''s scopes is denied.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Plandalf
provider_slug: plandalf-com
schemes: []
scope_count: 2
scope_names:
- mcp:use
- site-connection
scopes:
- description: Lets an MCP client call the Plandalf MCP server at admin.plandalf.dev/mcp (list and edit checkouts, products, prices and deadline timers; manage media and themes). The client prompts the user to sign in and approve this one scope.
  flows: []
  scope: mcp:use
- description: 'Not a named OAuth scope but a fixed allow-list the docs describe: a site-connection token can read the organization, offers, prices, links and subscriptions, create products and prices, manage links, cancel subscriptions, and read/write its own webhook endpoints. Anything else returns `403 This endpoint is outside the site connection scope`.'
  flows: []
  scope: site-connection
slug: plandalf-com-scopes
source_filename: plandalf-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://plandalf.com/docs/api/mcp\ndocs: https://plandalf.com/docs/api/mcp\ndescription: 'Plandalf does not publish a public OAuth 2.0 authorization endpoint\n  or a scopes table in its OpenAPI document (its securitySchemes are `bearer` HTTP\n  and `api_key` query). It does publish two scoped-token patterns: an MCP OAuth\n  flow requesting a single `mcp:use` scope, and a site-connection OAuth token (as\n  issued to the WordPress plugin) whose scope is a fixed allow-list of endpoints\n  described in prose. There is no public scopes catalog or app-registration page\n  in the docs.'\nscopes:\n- name: mcp:use\n  description: 'Lets an MCP client call the Plandalf MCP server at admin.plandalf.dev/mcp\n    (list and edit checkouts, products, prices and deadline timers; manage media\n    and themes). The client prompts the user to sign in and approve this one scope.'\n  source: https://plandalf.com/docs/api/mcp\n  granted_to: MCP clients\
  \ (Claude, ChatGPT, Cursor, Claude Code)\n- name: site-connection\n  description: 'Not a named OAuth scope but a fixed allow-list the docs describe:\n    a site-connection token can read the organization, offers, prices, links and\n    subscriptions, create products and prices, manage links, cancel subscriptions,\n    and read/write its own webhook endpoints. Anything else returns `403 This endpoint\n    is outside the site connection scope`.'\n  source: https://plandalf.com/docs/api/site-connection\n  granted_to: OAuth-connected apps (Plandalf WordPress plugin's site connection)\nauthorization_server: null\nauthorization_server_note: 'No `/oauth/authorize` or `/oauth/token` endpoint is published\n  for third-party apps; the MCP flow is initiated by the MCP client and the site-connection\n  flow by the Plandalf WordPress plugin. Users manage approved integrations under\n  Settings → Authorized Apps.'\n"
source_yaml_url: https://artifacts.apis.io/plandalf-com/scopes/plandalf-com-scopes.yml
summary_line: 2 scopes · bearer token (not OAuth)
tags:
- Checkout
- Payments
- Subscription
- Promotions
- Affiliates
- Automation
- Webhook
- Stripe
token_bound: true
token_urls: []
---
