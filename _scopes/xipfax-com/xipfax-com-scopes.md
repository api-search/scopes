---
api_specs:
- filename: xipfax-com-faxes-api-openapi.yml
  format: yaml
  label: XipHub Inc Faxes API
  slug: xipfax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-faxes-api-openapi.yml
- filename: xipfax-com-offices-api-openapi.yml
  format: yaml
  label: XipHub Inc Offices API
  slug: xipfax-com-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-offices-api-openapi.yml
- filename: xipfax-com-plan-api-openapi.yml
  format: yaml
  label: XipHub Inc Plan API
  slug: xipfax-com-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-plan-api-openapi.yml
- filename: xipfax-com-quote-api-openapi.yml
  format: yaml
  label: XipHub Inc Quote API
  slug: xipfax-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-quote-api-openapi.yml
- filename: xipfax-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: XipHub Inc Webhook endpoints API
  slug: xipfax-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-webhook-endpoints-api-openapi.yml
- filename: xipfax-com-webhooks-api-openapi.yml
  format: yaml
  label: XipHub Inc Webhooks API
  slug: xipfax-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-webhooks-api-openapi.yml
- filename: xipfax-com-draft-api-openapi.yml
  format: yaml
  label: XipHub Inc Draft API
  slug: xipfax-com-draft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipfax-com/openapi/xipfax-com-draft-api-openapi.yml
authorization_urls:
- https://backend.xipfax.com/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: XipHub Inc Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'XipHub Inc publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the XipHub Inc API on a user''s behalf.


  Tokens are issued from https://backend.xipfax.com/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: XipHub Inc
provider_slug: xipfax-com
schemes:
- description: An app’s access token for the resource `https://api.xipfax.com`, from XipFax’s OAuth server by the authorization code flow with PKCE (S256).
  flows:
  - authorizationUrl: https://backend.xipfax.com/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://backend.xipfax.com/auth/oauth2/token
  name: appToken
  source: openapi/xipfax-com-openapi.json
scope_count: 2
scope_names:
- fax
- offline_access
scopes:
- description: Every operation but registering and removing webhook endpoints, for the client who allowed the app.
  flows:
  - authorizationCode
  scope: fax
- description: A refresh token beside the access token.
  flows:
  - authorizationCode
  scope: offline_access
slug: xipfax-com-scopes
source_filename: xipfax-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/xipfax-com-openapi.json\nschemes:\n- name: appToken\n  source: openapi/xipfax-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://backend.xipfax.com/auth/oauth2/authorize\n    tokenUrl: https://backend.xipfax.com/auth/oauth2/token\n  description: An app’s access token for the resource `https://api.xipfax.com`, from XipFax’s\n    OAuth server by the authorization code flow with PKCE (S256).\nscopes:\n- scope: fax\n  description: Every operation but registering and removing webhook endpoints, for the client\n    who allowed the app.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xipfax-com-openapi.json\n- scope: offline_access\n  description: A refresh token beside the access token.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/xipfax-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/xipfax-com/scopes/xipfax-com-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Fax
- Online Fax
- Document Delivery
- IRS Fax Numbers
- AI Assistant
token_bound: false
token_urls:
- https://backend.xipfax.com/auth/oauth2/token
---
