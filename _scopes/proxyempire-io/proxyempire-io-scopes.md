---
api_specs:
- filename: proxyempire-io-filters-api-openapi.yml
  format: yaml
  label: ProxyEmpire Filters API
  slug: proxyempire-io-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-filters-api-openapi.yml
- filename: proxyempire-io-isp-proxies-api-openapi.yml
  format: yaml
  label: ProxyEmpire ISP Proxies API
  slug: proxyempire-io-isp-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-isp-proxies-api-openapi.yml
- filename: proxyempire-io-proxies-api-openapi.yml
  format: yaml
  label: ProxyEmpire Proxies API
  slug: proxyempire-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-proxies-api-openapi.yml
- filename: proxyempire-io-sub-users-api-openapi.yml
  format: yaml
  label: ProxyEmpire Sub Users API
  slug: proxyempire-io-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-sub-users-api-openapi.yml
- filename: proxyempire-io-user-api-openapi.yml
  format: yaml
  label: ProxyEmpire User API
  slug: proxyempire-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-user-api-openapi.yml
authorization_urls: []
description: ''
docs: https://panel.proxyempire.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ProxyEmpire Scopes
name_suffix: OAuth Scopes
note: The REST API does not declare OAuth2; personal access tokens are scoped by "abilities", documented in the API reference's Token abilities table. A token missing the required ability is rejected with 403 before any work is done. The MCP server's OAuth connection grants read-only access.
oauth_evidence: true
overview: 'ProxyEmpire publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ProxyEmpire API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ProxyEmpire
provider_slug: proxyempire-io
schemes: []
scope_count: 5
scope_names:
- read
- create
- update
- delete
- isp-orders
scopes:
- description: Reading your account, sub-users and analytics
  flows: []
  scope: read
- description: Creating sub-users
  flows: []
  scope: create
- description: Updating sub-users (incl. bandwidth transfers); turning ISP Proxies Auto Renew on or off (Auto Renew spends IP credits when an IP renews)
  flows: []
  scope: update
- description: Deleting and restoring sub-users
  flows: []
  scope: delete
- description: Ordering and renewing ISP Proxies IPs — spends IP credits. Not included in create; give it only to tokens that may spend your credits
  flows: []
  scope: isp-orders
slug: proxyempire-io-scopes
source_filename: proxyempire-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://panel.proxyempire.io/docs/openapi.json\ndocs: https://panel.proxyempire.io/docs\nnote: The REST API does not declare OAuth2; personal access tokens are scoped by \"abilities\", documented in the API reference's Token abilities table. A token missing the required ability is rejected with 403 before any work is done. The MCP server's OAuth connection grants read-only access.\nscheme: token-abilities\nscopes:\n- name: read\n  description: Reading your account, sub-users and analytics\n- name: create\n  description: Creating sub-users\n- name: update\n  description: Updating sub-users (incl. bandwidth transfers); turning ISP Proxies Auto Renew on or off (Auto Renew spends IP credits when an IP renews)\n- name: delete\n  description: Deleting and restoring sub-users\n- name: isp-orders\n  description: Ordering and renewing ISP Proxies IPs — spends IP credits. Not included in create; give it only to tokens that may spend\
  \ your credits\n"
source_yaml_url: https://artifacts.apis.io/proxyempire-io/scopes/proxyempire-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Proxies
- Residential Proxies
- Mobile Proxies
- Datacenter Proxies
- Web Scraping
- MCP
token_bound: false
token_urls: []
---
