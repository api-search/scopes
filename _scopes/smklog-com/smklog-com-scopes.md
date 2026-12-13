---
api_specs:
- filename: smklog-com-operations-api-openapi.yml
  format: yaml
  label: SMKlog Operations API
  slug: smklog-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-operations-api-openapi.yml
- filename: smklog-com-dimensional-weight-api-openapi.yml
  format: yaml
  label: SMKlog Dimensional Weight API
  slug: smklog-com-dimensional-weight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-dimensional-weight-api-openapi.yml
- filename: smklog-com-holiday-shipping-api-openapi.yml
  format: yaml
  label: SMKlog Holiday Shipping API
  slug: smklog-com-holiday-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-holiday-shipping-api-openapi.yml
- filename: smklog-com-payments-api-openapi.yml
  format: yaml
  label: SMKlog Payments API
  slug: smklog-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-payments-api-openapi.yml
- filename: smklog-com-price-index-api-openapi.yml
  format: yaml
  label: SMKlog Price Index API
  slug: smklog-com-price-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-price-index-api-openapi.yml
- filename: smklog-com-refunds-api-openapi.yml
  format: yaml
  label: SMKlog Refunds API
  slug: smklog-com-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-refunds-api-openapi.yml
- filename: smklog-com-shipping-rates-api-openapi.yml
  format: yaml
  label: SMKlog Shipping Rates API
  slug: smklog-com-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-shipping-rates-api-openapi.yml
- filename: smklog-com-shipping-restrictions-api-openapi.yml
  format: yaml
  label: SMKlog Shipping Restrictions API
  slug: smklog-com-shipping-restrictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-shipping-restrictions-api-openapi.yml
- filename: smklog-com-tracking-api-openapi.yml
  format: yaml
  label: SMKlog Tracking API
  slug: smklog-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-tracking-api-openapi.yml
- filename: smklog-com-webhooks-api-openapi.yml
  format: yaml
  label: SMKlog Webhooks API
  slug: smklog-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-webhooks-api-openapi.yml
- filename: smklog-com-checkout-api-openapi.yml
  format: yaml
  label: SMKlog Checkout API
  slug: smklog-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-checkout-api-openapi.yml
- filename: smklog-com-quotes-api-openapi.yml
  format: yaml
  label: SMKlog Quotes API
  slug: smklog-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-quotes-api-openapi.yml
authorization_urls: []
description: The OpenAPI declares no securitySchemes (0-working/derive-oauth-scopes.py found nothing to derive), because the API is open; OAuth exists only as an optional rate-limit tier. The RFC 8414 metadata publishes one scope, quote, one grant (client_credentials) and two token-endpoint auth methods. Registration is manual by email; there is no authorization endpoint, no user identity and no dynamic client registration.
docs: https://smklog.com/auth.md
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: SMKlog Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SMKlog publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SMKlog API on a user''s behalf.


  Tokens are issued from https://quote-api.smklog.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SMKlog
provider_slug: smklog-com
schemes:
- flows:
  - flow: clientCredentials
    scopes:
      quote: Raise the per-client hourly quote bucket on POST /quote (and the shared MCP bucket)
    tokenUrl: https://quote-api.smklog.com/oauth/token
    token_endpoint_auth_methods:
    - client_secret_basic
    - client_secret_post
  issuer: https://quote-api.smklog.com
  name: SMKlog client_credentials
  registration:
    dynamic_client_registration: false
    method: manual_email
    note: '"credentials are issued manually and the secret is shown exactly once" — auth.md'
    uri: mailto:info@smklog.com
  revocation: operator-initiated by email; "existing tokens die with the client" — auth.md
  source: https://quote-api.smklog.com/.well-known/oauth-authorization-server
  token:
    bearer_methods:
    - header
    format: opaque bearer, prefix smk_at_
    lifetime: one hour (auth.md)
  type: oauth2
scope_count: 1
scope_names:
- quote
scopes:
- description: The only published scope. Grants a dedicated hourly rate-limit bucket for quoting; it adds no user identity and no payment powers ("purchases still happen on smklog.com behind the human consent gates, whoever holds the token").
  flows:
  - clientCredentials
  scope: quote
slug: smklog-com-scopes
source_filename: smklog-com-scopes.yml
source_heading: OAuth Scopes
source_url: https://quote-api.smklog.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-09-19'\nmethod: searched\nsource: https://quote-api.smklog.com/.well-known/oauth-authorization-server\ndocs: https://smklog.com/auth.md\nsources:\n- https://quote-api.smklog.com/.well-known/oauth-authorization-server\n- https://smklog.com/.well-known/oauth-authorization-server\n- https://quote-api.smklog.com/.well-known/oauth-protected-resource\n- https://smklog.com/auth.md\ndescription: >-\n  The OpenAPI declares no securitySchemes (0-working/derive-oauth-scopes.py found nothing to derive), because the\n  API is open; OAuth exists only as an optional rate-limit tier. The RFC 8414 metadata publishes one scope,\n  quote, one grant (client_credentials) and two token-endpoint auth methods. Registration is manual by email;\n  there is no authorization endpoint, no user identity and no dynamic client registration.\nschemes:\n- name: SMKlog client_credentials\n  type: oauth2\n  source: https://quote-api.smklog.com/.well-known/oauth-authorization-server\n  issuer:\
  \ https://quote-api.smklog.com\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://quote-api.smklog.com/oauth/token\n    token_endpoint_auth_methods: [client_secret_basic, client_secret_post]\n    scopes: {quote: 'Raise the per-client hourly quote bucket on POST /quote (and the shared MCP bucket)'}\n  token:\n    format: opaque bearer, prefix smk_at_\n    lifetime: one hour (auth.md)\n    bearer_methods: [header]\n  registration:\n    method: manual_email\n    uri: mailto:info@smklog.com\n    dynamic_client_registration: false\n    note: '\"credentials are issued manually and the secret is shown exactly once\" — auth.md'\n  revocation: 'operator-initiated by email; \"existing tokens die with the client\" — auth.md'\nscopes:\n- scope: quote\n  description: The only published scope. Grants a dedicated hourly rate-limit bucket for quoting; it adds no user identity and no payment powers (\"purchases still happen on smklog.com behind the human consent gates, whoever holds the token\"\
  ).\n  flows: [clientCredentials]\n  sources: [https://quote-api.smklog.com/.well-known/oauth-authorization-server, https://smklog.com/auth.md]\nobserved:\n- 'POST /oauth/token grant_type=client_credentials without credentials -> 401 {\"error\":\"invalid_client\"} (2026-09-19)'\n"
source_yaml_url: https://artifacts.apis.io/smklog-com/scopes/smklog-com-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- Company
- Shipping
- Logistics
- Parcel Shipping
- Shipping Rates
- Shipping Labels
- E-Commerce
- Agents
- MCP
- A2A
token_bound: false
token_urls:
- https://quote-api.smklog.com/oauth/token
---
