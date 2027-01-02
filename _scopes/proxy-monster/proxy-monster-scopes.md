---
api_specs:
- filename: proxy-monster-account-api-openapi.yml
  format: yaml
  label: proxy.monster Account API
  slug: proxy-monster-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-account-api-openapi.yml
- filename: proxy-monster-catalog-and-prices-api-openapi.yml
  format: yaml
  label: proxy.monster Catalog and prices API
  slug: proxy-monster-catalog-and-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-catalog-and-prices-api-openapi.yml
- filename: proxy-monster-invoices-api-openapi.yml
  format: yaml
  label: proxy.monster Invoices API
  slug: proxy-monster-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-invoices-api-openapi.yml
- filename: proxy-monster-orders-api-openapi.yml
  format: yaml
  label: proxy.monster Orders API
  slug: proxy-monster-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-orders-api-openapi.yml
- filename: proxy-monster-reseller-api-openapi.yml
  format: yaml
  label: proxy.monster Reseller API
  slug: proxy-monster-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-reseller-api-openapi.yml
- filename: proxy-monster-services-api-openapi.yml
  format: yaml
  label: proxy.monster Services API
  slug: proxy-monster-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-services-api-openapi.yml
- filename: proxy-monster-system-api-openapi.yml
  format: yaml
  label: proxy.monster System API
  slug: proxy-monster-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-system-api-openapi.yml
- filename: proxy-monster-usage-api-openapi.yml
  format: yaml
  label: proxy.monster Usage API
  slug: proxy-monster-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-usage-api-openapi.yml
- filename: proxy-monster-webhooks-api-openapi.yml
  format: yaml
  label: proxy.monster Webhooks API
  slug: proxy-monster-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://dashboard.proxy.monster/docs/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: proxy.monster Scopes
name_suffix: OAuth Scopes
note: API tokens (bearer, pm_live_…) carry scopes chosen in the dashboard (Developers → API tokens); the OpenAPI declares them only in the bearerAuth description and per operation. The MCP server also accepts OAuth sign-in (https://proxy.monster/mcp/).
oauth_evidence: true
overview: 'proxy.monster publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the proxy.monster API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: proxy.monster
provider_slug: proxy-monster
schemes: []
scope_count: 4
scope_names:
- read
- orders
- manage
- reseller
scopes:
- description: Read the account, catalog, services, usage and invoices.
  flows: []
  scope: read
- description: Place, renew and top up orders, paid from your balance.
  flows: []
  scope: orders
- description: Change services (IP allow-lists, credentials, labels) and webhooks.
  flows: []
  scope: manage
- description: Sub-users, traffic allocation, bulk orders and exports.
  flows: []
  scope: reseller
slug: proxy-monster-scopes
source_filename: proxy-monster-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dashboard.proxy.monster/docs/api\ndocs: https://dashboard.proxy.monster/docs/api\nnote: API tokens (bearer, pm_live_…) carry scopes chosen in the dashboard (Developers → API tokens); the OpenAPI declares them only in the bearerAuth description and per operation. The MCP server also accepts\n  OAuth sign-in (https://proxy.monster/mcp/).\nscopes:\n- name: read\n  description: Read the account, catalog, services, usage and invoices.\n- name: orders\n  description: Place, renew and top up orders, paid from your balance.\n- name: manage\n  description: Change services (IP allow-lists, credentials, labels) and webhooks.\n- name: reseller\n  description: Sub-users, traffic allocation, bulk orders and exports.\n"
source_yaml_url: https://artifacts.apis.io/proxy-monster/scopes/proxy-monster-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Proxies
- Residential Proxies
- Datacenter Proxies
- SOCKS5
- Web Scraping
- MCP
token_bound: false
token_urls: []
---
