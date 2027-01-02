---
api_specs:
- filename: nox-metals-health-api-openapi.yml
  format: yaml
  label: Nox Metals Health API
  slug: nox-metals-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-health-api-openapi.yml
- filename: nox-metals-materials-api-openapi.yml
  format: yaml
  label: Nox Metals Materials API
  slug: nox-metals-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-materials-api-openapi.yml
- filename: nox-metals-noxdrops-api-openapi.yml
  format: yaml
  label: Nox Metals Nox Drops API
  slug: nox-metals-noxdrops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-noxdrops-api-openapi.yml
- filename: nox-metals-orders-api-openapi.yml
  format: yaml
  label: Nox Metals Orders API
  slug: nox-metals-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-orders-api-openapi.yml
- filename: nox-metals-prices-api-openapi.yml
  format: yaml
  label: Nox Metals Prices API
  slug: nox-metals-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-prices-api-openapi.yml
- filename: nox-metals-rfqs-api-openapi.yml
  format: yaml
  label: Nox Metals RFQs API
  slug: nox-metals-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-rfqs-api-openapi.yml
- filename: nox-metals-webhooks-api-openapi.yml
  format: yaml
  label: Nox Metals Webhooks API
  slug: nox-metals-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://noxmetals.com/api-docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Nox Metals Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Nox Metals publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nox Metals API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nox Metals
provider_slug: nox-metals
schemes: []
scope_count: 2
scope_names:
- rfqs:read
- rfqs:write
scopes:
- description: Required to call the NoxDrops read endpoints (GET /api/v1/drops, GET /api/v1/drops/{id}) and the price-lookup endpoint (POST /api/v1/prices).
  flows: []
  scope: rfqs:read
- description: Required to create a NoxDrop quote (POST /api/v1/drops/quotes).
  flows: []
  scope: rfqs:write
slug: nox-metals-scopes
source_filename: nox-metals-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/nox-metals-openapi.yml\ndocs: https://noxmetals.com/api-docs\nnotes: >-\n  The OpenAPI contract names two scopes in its 403 response descriptions; there\n  is no OAuth 2 scope registry because authentication is an API key. A key that\n  lacks the required scope returns 403 `forbidden` with message\n  \"Key lacks required scope\".\nscopes:\n- name: rfqs:read\n  description: >-\n    Required to call the NoxDrops read endpoints (GET /api/v1/drops, GET\n    /api/v1/drops/{id}) and the price-lookup endpoint (POST /api/v1/prices).\n  operations:\n  - DropsController_list\n  - DropsController_getOne\n  - PricesController_lookup\n- name: rfqs:write\n  description: >-\n    Required to create a NoxDrop quote (POST /api/v1/drops/quotes).\n  operations:\n  - DropQuotesController_create\n"
source_yaml_url: https://artifacts.apis.io/nox-metals/scopes/nox-metals-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Aluminum
- Metals Supplier
- Cut-to-Size Metal
- Industrial Materials
- Manufacturing
- Fabrication
- Supply Chain
token_bound: false
token_urls: []
---
