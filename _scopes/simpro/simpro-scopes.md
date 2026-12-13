---
api_specs:
- filename: simpro-companies-api-openapi.yml
  format: yaml
  label: Simpro Companies API
  slug: simpro-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-companies-api-openapi.yml
- filename: simpro-cost-centers-api-openapi.yml
  format: yaml
  label: Simpro Cost Centers API
  slug: simpro-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-cost-centers-api-openapi.yml
- filename: simpro-customers-api-openapi.yml
  format: yaml
  label: Simpro Customers API
  slug: simpro-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-customers-api-openapi.yml
- filename: simpro-invoices-api-openapi.yml
  format: yaml
  label: Simpro Invoices API
  slug: simpro-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-invoices-api-openapi.yml
- filename: simpro-jobs-api-openapi.yml
  format: yaml
  label: Simpro Jobs API
  slug: simpro-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-jobs-api-openapi.yml
- filename: simpro-quotes-api-openapi.yml
  format: yaml
  label: Simpro Quotes API
  slug: simpro-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-quotes-api-openapi.yml
- filename: simpro-schedules-api-openapi.yml
  format: yaml
  label: Simpro Schedules API
  slug: simpro-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-schedules-api-openapi.yml
- filename: simpro-sites-api-openapi.yml
  format: yaml
  label: Simpro Sites API
  slug: simpro-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-sites-api-openapi.yml
- filename: simpro-stock-api-openapi.yml
  format: yaml
  label: Simpro Stock API
  slug: simpro-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-stock-api-openapi.yml
- filename: simpro-vendor-orders-api-openapi.yml
  format: yaml
  label: Simpro Vendor Orders API
  slug: simpro-vendor-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-vendor-orders-api-openapi.yml
- filename: simpro-webhooks-api-openapi.yml
  format: yaml
  label: Simpro Webhooks API
  slug: simpro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpro/openapi/simpro-webhooks-api-openapi.yml
authorization_urls:
- https://your-build.simprosuite.com/oauth2/authorize
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Simpro Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Simpro uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://your-build.simprosuite.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Simpro
provider_slug: simpro
schemes:
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-companies-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-cost-centers-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-customers-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-invoices-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-jobs-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-quotes-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-schedules-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-sites-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-stock-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-vendor-orders-api-openapi.yml
- description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`. Both the client credentials and authorization code grants are supported depending on how the API application is registered on the build.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  - authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://your-build.simprosuite.com/oauth2/token
  name: oauth2
  source: openapi/simpro-webhooks-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: simpro-scopes
source_filename: simpro-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: none\nsource: openapi/simpro-companies-api-openapi.yml, openapi/simpro-cost-centers-api-openapi.yml,\n  openapi/simpro-customers-api-openapi.yml, openapi/simpro-invoices-api-openapi.yml, openapi/simpro-jobs-api-openapi.yml,\n  openapi/simpro-quotes-api-openapi.yml, openapi/simpro-schedules-api-openapi.yml, openapi/simpro-sites-api-openapi.yml,\n  openapi/simpro-stock-api-openapi.yml, openapi/simpro-vendor-orders-api-openapi.yml, openapi/simpro-webhooks-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/simpro-companies-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token\
  \ and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-cost-centers-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-customers-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n   \
  \ tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-invoices-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n\
  \    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-jobs-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-quotes-api-openapi.yml\n\
  \  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-schedules-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s\
  \ own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-sites-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n \
  \ source: openapi/simpro-stock-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-vendor-orders-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n\
  \  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application is registered on the build.'\n- name: oauth2\n  source: openapi/simpro-webhooks-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://your-build.simprosuite.com/oauth2/authorize\n    tokenUrl: https://your-build.simprosuite.com/oauth2/token\n  description: 'OAuth2 issued by the customer''s own Simpro build. Access tokens are obtained\n    from https://{build}.simprosuite.com/oauth2/token and sent as `Authorization: Bearer ACCESS_TOKEN`.\n    Both the client credentials and authorization code grants are supported depending on how\n    the API application\
  \ is registered on the build.'\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/simpro/scopes/simpro-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Field Service Management
- Trade
- Job Management
- Project Management
- Scheduling
- Inventory
- Estimating
- Workforce
- Software-as-a-Service
- Contractors
token_bound: false
token_urls:
- https://your-build.simprosuite.com/oauth2/token
---
