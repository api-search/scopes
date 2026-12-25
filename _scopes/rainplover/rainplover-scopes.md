---
api_specs:
- filename: rainplover-account-api-openapi.yml
  format: yaml
  label: Rainplover Account API
  slug: rainplover-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-account-api-openapi.yml
- filename: rainplover-accounts-api-openapi.yml
  format: yaml
  label: Rainplover Accounts API
  slug: rainplover-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-accounts-api-openapi.yml
- filename: rainplover-alerts-api-openapi.yml
  format: yaml
  label: Rainplover Alerts API
  slug: rainplover-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-alerts-api-openapi.yml
- filename: rainplover-earthquakes-api-openapi.yml
  format: yaml
  label: Rainplover Earthquakes API
  slug: rainplover-earthquakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-earthquakes-api-openapi.yml
- filename: rainplover-forecast-api-openapi.yml
  format: yaml
  label: Rainplover Forecast API
  slug: rainplover-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-forecast-api-openapi.yml
- filename: rainplover-places-api-openapi.yml
  format: yaml
  label: Rainplover Places API
  slug: rainplover-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-places-api-openapi.yml
- filename: rainplover-pricing-api-openapi.yml
  format: yaml
  label: Rainplover Pricing API
  slug: rainplover-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-pricing-api-openapi.yml
- filename: rainplover-subscriptions-api-openapi.yml
  format: yaml
  label: Rainplover Subscriptions API
  slug: rainplover-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-subscriptions-api-openapi.yml
- filename: rainplover-usage-api-openapi.yml
  format: yaml
  label: Rainplover Usage API
  slug: rainplover-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-usage-api-openapi.yml
authorization_urls:
- https://rainplover.com/v1/oauth/authorize
description: ''
docs: https://rainplover.com/.well-known/api-onboarding
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Rainplover Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only an http bearer scheme; OAuth (authorization_code + refresh_token, PKCE in a browser) is published in the authorization-server metadata and the onboarding descriptor. "API keys are not scoped. OAuth tokens carry these scopes and work only on this site." The docs publish no per-scope descriptions; a missing scope answers insufficient_scope naming `required_scope`.
oauth_evidence: true
overview: 'Rainplover publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Rainplover API on a user''s behalf.


  Tokens are issued from https://rainplover.com/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Rainplover
provider_slug: rainplover
schemes: []
scope_count: 3
scope_names:
- weather:read
- weather:subscribe
- account:read
scopes:
- description: ''
  flows: []
  scope: weather:read
- description: ''
  flows: []
  scope: weather:subscribe
- description: ''
  flows: []
  scope: account:read
slug: rainplover-scopes
source_filename: rainplover-scopes.yml
source_heading: OAuth Scopes
source_url: https://rainplover.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://rainplover.com/.well-known/oauth-authorization-server\nsources:\n- https://rainplover.com/.well-known/oauth-authorization-server\n- https://rainplover.com/.well-known/api-onboarding\n- https://rainplover.com/problems/#insufficient_scope\ndocs: https://rainplover.com/.well-known/api-onboarding\nnote: The OpenAPI declares only an http bearer scheme; OAuth (authorization_code + refresh_token, PKCE in a browser) is published in the\n  authorization-server metadata and the onboarding descriptor. \"API keys are not scoped. OAuth tokens carry these scopes and work only\n  on this site.\" The docs publish no per-scope descriptions; a missing scope answers insufficient_scope naming `required_scope`.\nauthorization_url: https://rainplover.com/v1/oauth/authorize\ntoken_url: https://rainplover.com/v1/oauth/token\nscopes:\n- name: weather:read\n  description: null\n- name: weather:subscribe\n  description: null\n- name: account:read\n\
  \  description: null\n"
source_yaml_url: https://artifacts.apis.io/rainplover/scopes/rainplover-scopes.yml
summary_line: 3 scopes
tags:
- Weather API
- Alerts
- Earthquakes
- AI Agents
- Developers
- Subscription
- Data
token_bound: false
token_urls:
- https://rainplover.com/v1/oauth/token
---
