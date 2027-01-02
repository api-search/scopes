---
api_specs:
- filename: upcall-answers-api-openapi.yml
  format: yaml
  label: Upcall Answers API
  slug: upcall-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-answers-api-openapi.yml
- filename: upcall-calls-api-openapi.yml
  format: yaml
  label: Upcall Calls API
  slug: upcall-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-calls-api-openapi.yml
- filename: upcall-campaigns-api-openapi.yml
  format: yaml
  label: Upcall Campaigns API
  slug: upcall-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-campaigns-api-openapi.yml
- filename: upcall-contacts-api-openapi.yml
  format: yaml
  label: Upcall Contacts API
  slug: upcall-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-contacts-api-openapi.yml
- filename: upcall-oauthauthorizedapplications-api-openapi.yml
  format: yaml
  label: Upcall OAUTH Authorized Applications API
  slug: upcall-oauthauthorizedapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-oauthauthorizedapplications-api-openapi.yml
- filename: upcall-questions-api-openapi.yml
  format: yaml
  label: Upcall Questions API
  slug: upcall-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-questions-api-openapi.yml
- filename: upcall-webhooks-api-openapi.yml
  format: yaml
  label: Upcall Webhooks API
  slug: upcall-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-webhooks-api-openapi.yml
- filename: upcall-custom-fields-api-openapi.yml
  format: yaml
  label: Upcall Custom Fields API
  slug: upcall-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-custom-fields-api-openapi.yml
authorization_urls:
- https://www.upcall.com/oauth/authorize
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Upcall Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Upcall publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Upcall API on a user''s behalf.


  Tokens are issued from https://www.upcall.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Upcall
provider_slug: upcall
schemes:
- flows:
  - authorizationUrl: https://www.upcall.com/oauth/authorize
    flow: clientCredentials
    tokenUrl: https://www.upcall.com/oauth/token
  name: oauth2
  source: openapi/upcall-openapi.yml
scope_count: 1
scope_names:
- public
scopes:
- description: Read/write data
  flows:
  - clientCredentials
  scope: public
slug: upcall-scopes
source_filename: upcall-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/upcall-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/upcall-openapi.yml\n  flows:\n  - flow: clientCredentials\n    authorizationUrl: https://www.upcall.com/oauth/authorize\n    tokenUrl: https://www.upcall.com/oauth/token\nscopes:\n- scope: public\n  description: Read/write data\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/upcall-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/upcall/scopes/upcall-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- Company
- Outbound Calling
- Lead Qualification
- Call Center
- Sales
- Telemarketing
- Appointment-Setting
- MCP
token_bound: false
token_urls:
- https://www.upcall.com/oauth/token
---
