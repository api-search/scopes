---
api_specs:
- filename: coproxy-io-account-api-openapi.yml
  format: yaml
  label: CoProxy Account API
  slug: coproxy-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-account-api-openapi.yml
- filename: coproxy-io-browser-extension-api-openapi.yml
  format: yaml
  label: CoProxy Browser extension API
  slug: coproxy-io-browser-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-browser-extension-api-openapi.yml
- filename: coproxy-io-invoices-api-openapi.yml
  format: yaml
  label: CoProxy Invoices API
  slug: coproxy-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-invoices-api-openapi.yml
- filename: coproxy-io-meta-api-openapi.yml
  format: yaml
  label: CoProxy Meta API
  slug: coproxy-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-meta-api-openapi.yml
- filename: coproxy-io-notifications-api-openapi.yml
  format: yaml
  label: CoProxy Notifications API
  slug: coproxy-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-notifications-api-openapi.yml
- filename: coproxy-io-plans-api-openapi.yml
  format: yaml
  label: CoProxy Plans API
  slug: coproxy-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-plans-api-openapi.yml
- filename: coproxy-io-proxy-credentials-api-openapi.yml
  format: yaml
  label: CoProxy Proxy credentials API
  slug: coproxy-io-proxy-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-proxy-credentials-api-openapi.yml
- filename: coproxy-io-referrals-api-openapi.yml
  format: yaml
  label: CoProxy Referrals API
  slug: coproxy-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-referrals-api-openapi.yml
- filename: coproxy-io-services-api-openapi.yml
  format: yaml
  label: CoProxy Services API
  slug: coproxy-io-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-services-api-openapi.yml
- filename: coproxy-io-wallet-api-openapi.yml
  format: yaml
  label: CoProxy Wallet API
  slug: coproxy-io-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-wallet-api-openapi.yml
authorization_urls: []
description: ''
docs: https://coproxy.io/docs/ai-assistants
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CoProxy Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CoProxy publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CoProxy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CoProxy
provider_slug: coproxy-io
schemes: []
scope_count: 2
scope_names:
- read_only
- complete
scopes:
- description: 'Read only: look at plans, prices and quotes, services, proxy lists, locations, usage and errors, invoices, notifications and referral statistics. Anything that changes returns 403 READ_ONLY_ACCESS.'
  flows: []
  scope: read_only
- description: 'Complete: everything in read only, and also change service settings and names, proxy logins and notification preferences, mark notifications read; order a service, pay an invoice, top up the wallet, turn automatic renewal on or off, cancel a service and withdraw referral earnings.'
  flows: []
  scope: complete
slug: coproxy-io-scopes
source_filename: coproxy-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://mcp.coproxy.io/.well-known/oauth-protected-resource\n- https://coproxy.io/docs/ai-assistants\ndocs: https://coproxy.io/docs/ai-assistants\napplies_to: CoProxy MCP server (https://mcp.coproxy.io/mcp); the REST API itself uses a bearer API key with no scopes\nscopes:\n- name: read_only\n  description: 'Read only: look at plans, prices and quotes, services, proxy lists, locations, usage and errors, invoices, notifications and referral statistics. Anything that changes returns 403 READ_ONLY_ACCESS.'\n- name: complete\n  description: 'Complete: everything in read only, and also change service settings and names, proxy logins and notification preferences, mark notifications read; order a service, pay an invoice, top up\n    the wallet, turn automatic renewal on or off, cancel a service and withdraw referral earnings.'\n"
source_yaml_url: https://artifacts.apis.io/coproxy-io/scopes/coproxy-io-scopes.yml
summary_line: 2 scopes
tags:
- Proxies
- Residential Proxies
- Datacenter Proxies
- Mobile Proxies
- Web Scraping
- Data Collection
- MCP
token_bound: false
token_urls: []
---
