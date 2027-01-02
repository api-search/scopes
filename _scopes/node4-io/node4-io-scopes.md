---
api_specs:
- filename: node4-io-account-api-openapi.yml
  format: yaml
  label: Node4 Account API
  slug: node4-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-account-api-openapi.yml
- filename: node4-io-billing-api-openapi.yml
  format: yaml
  label: Node4 Billing API
  slug: node4-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-billing-api-openapi.yml
- filename: node4-io-credentials-api-openapi.yml
  format: yaml
  label: Node4 Credentials API
  slug: node4-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-credentials-api-openapi.yml
- filename: node4-io-gateways-api-openapi.yml
  format: yaml
  label: Node4 Gateways API
  slug: node4-io-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-gateways-api-openapi.yml
- filename: node4-io-geo-api-openapi.yml
  format: yaml
  label: Node4 Geo API
  slug: node4-io-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-geo-api-openapi.yml
- filename: node4-io-ip-whitelist-api-openapi.yml
  format: yaml
  label: Node4 IP whitelist API
  slug: node4-io-ip-whitelist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-ip-whitelist-api-openapi.yml
- filename: node4-io-proxies-api-openapi.yml
  format: yaml
  label: Node4 Proxies API
  slug: node4-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-proxies-api-openapi.yml
- filename: node4-io-purchasing-api-openapi.yml
  format: yaml
  label: Node4 Purchasing API
  slug: node4-io-purchasing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-purchasing-api-openapi.yml
- filename: node4-io-sub-users-api-openapi.yml
  format: yaml
  label: Node4 Sub Users API
  slug: node4-io-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-sub-users-api-openapi.yml
- filename: node4-io-support-restricted-api-openapi.yml
  format: yaml
  label: Node4 Support (restricted) API
  slug: node4-io-support-restricted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-support-restricted-api-openapi.yml
- filename: node4-io-usage-api-openapi.yml
  format: yaml
  label: Node4 Usage API
  slug: node4-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-usage-api-openapi.yml
- filename: node4-io-webhooks-api-openapi.yml
  format: yaml
  label: Node4 Webhooks API
  slug: node4-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://node4.io/help/proxy-management-api#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Node4 Scopes
name_suffix: OAuth Scopes
note: REST API keys (n4k_ prefix) carry permission scopes chosen at creation; each endpoint needs exactly one. The MCP connector uses OAuth scopes node4:read and node4:write (from https://node4.io/.well-known/oauth-protected-resource).
oauth_evidence: true
overview: 'Node4 publishes 15 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Node4 API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Node4
provider_slug: node4-io
schemes: []
scope_count: 15
scope_names:
- read:proxies
- write:proxies
- read:usage
- read:subscription
- write:subscription
- read:orders
- write:orders
- read:billing
- read:profile
- write:ip-whitelist
- write:credentials
- read:notifications
- write:webhooks
- node4:read
- node4:write
scopes:
- description: Proxies and their credentials, proxy health, status, gateways and gateway connection strings, live connections, credentials and sub-users, location coverage
  flows: []
  scope: read:proxies
- description: Refresh or replace a static proxy's IP
  flows: []
  scope: write:proxies
- description: Bandwidth and usage history, per proxy and per sub-user
  flows: []
  scope: read:usage
- description: The subscription, purchasable plans and add-ons, auto top-up and alert settings
  flows: []
  scope: read:subscription
- description: Change auto top-up and usage alert settings
  flows: []
  scope: write:subscription
- description: Order history and single-order status
  flows: []
  scope: read:orders
- description: Buy plans, top-ups and IP slots (spends money)
  flows: []
  scope: write:orders
- description: Account credit, invoices and invoice PDFs
  flows: []
  scope: read:billing
- description: Profile and the IP whitelist
  flows: []
  scope: read:profile
- description: Add and remove whitelist entries
  flows: []
  scope: write:ip-whitelist
- description: Create, change, disable and delete credentials and sub-users
  flows: []
  scope: write:credentials
- description: Account notifications
  flows: []
  scope: read:notifications
- description: List, create and delete webhooks
  flows: []
  scope: write:webhooks
- description: MCP connector read access (default)
  flows: []
  scope: node4:read
- description: MCP connector change tools, granted only when the customer allows changes while connecting
  flows: []
  scope: node4:write
slug: node4-io-scopes
source_filename: node4-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://node4.io/help/proxy-management-api\ndocs: https://node4.io/help/proxy-management-api#scopes\nnote: REST API keys (n4k_ prefix) carry permission scopes chosen at creation; each endpoint needs exactly one. The MCP connector uses OAuth scopes node4:read and node4:write (from https://node4.io/.well-known/oauth-protected-resource).\nscopes:\n- name: read:proxies\n  description: Proxies and their credentials, proxy health, status, gateways and gateway connection strings, live connections, credentials and sub-users, location coverage\n  surface: rest-api-key\n- name: write:proxies\n  description: Refresh or replace a static proxy's IP\n  surface: rest-api-key\n- name: read:usage\n  description: Bandwidth and usage history, per proxy and per sub-user\n  surface: rest-api-key\n- name: read:subscription\n  description: The subscription, purchasable plans and add-ons, auto top-up and alert settings\n  surface: rest-api-key\n-\
  \ name: write:subscription\n  description: Change auto top-up and usage alert settings\n  surface: rest-api-key\n- name: read:orders\n  description: Order history and single-order status\n  surface: rest-api-key\n- name: write:orders\n  description: Buy plans, top-ups and IP slots (spends money)\n  surface: rest-api-key\n- name: read:billing\n  description: Account credit, invoices and invoice PDFs\n  surface: rest-api-key\n- name: read:profile\n  description: Profile and the IP whitelist\n  surface: rest-api-key\n- name: write:ip-whitelist\n  description: Add and remove whitelist entries\n  surface: rest-api-key\n- name: write:credentials\n  description: Create, change, disable and delete credentials and sub-users\n  surface: rest-api-key\n- name: read:notifications\n  description: Account notifications\n  surface: rest-api-key\n- name: write:webhooks\n  description: List, create and delete webhooks\n  surface: rest-api-key\n- name: node4:read\n  description: MCP connector read access\
  \ (default)\n  surface: mcp-oauth\n- name: node4:write\n  description: MCP connector change tools, granted only when the customer allows changes while connecting\n  surface: mcp-oauth\n"
source_yaml_url: https://artifacts.apis.io/node4-io/scopes/node4-io-scopes.yml
summary_line: 15 scopes
tags:
- Company
- Proxies
- Web Scraping
- Datacenter Proxies
- Residential Proxies
- Networking
- MCP
- Data Collection
token_bound: false
token_urls: []
---
