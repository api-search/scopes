---
api_specs:
- filename: hopin-to-openapi.yml
  format: yaml
  label: RingCentral Events API (formerly Hopin)
  slug: ringcentral-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin-to/openapi/hopin-to-openapi.yml
authorization_urls:
- /oauth/authorize
description: ''
docs: https://developer.events.ringcentral.com/external-api/guides/authentication
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Hopin Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Hopin publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hopin API on a user''s behalf.


  Tokens are issued from /oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hopin
provider_slug: hopin-to
schemes:
- description: "This API uses OAuth 2 with the auth code grant flow. In order to get OAuth details,\n            organisers need to contact support: https://support.ringcentral.com/events.html/."
  flows:
  - authorizationUrl: /oauth/authorize
    flow: authorizationCode
    tokenUrl: /oauth/token
  name: OAuth
  source: openapi/hopin-to-openapi.yml
scope_count: 3
scope_names:
- api
- api:data_subscription:write
- api:data_subscription:read
scopes:
- description: base scope for all calls not otherwise covered by another scope
  flows: []
  scope: api
- description: required for creating a new subscription
  flows: []
  scope: api:data_subscription:write
- description: ''
  flows: []
  scope: api:data_subscription:read
slug: hopin-to-scopes
source_filename: hopin-to-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://developer.events.ringcentral.com/external-api/guides/authentication\nschemes:\n- name: OAuth\n  source: openapi/hopin-to-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /oauth/authorize\n    tokenUrl: /oauth/token\n  description: \"This API uses OAuth 2 with the auth code grant flow. In order to get OAuth details,\\n            organisers need to contact support: https://support.ringcentral.com/events.html/.\"\nscopes:\n- scope: api\n  description: base scope for all calls not otherwise covered by another scope\n  sources:\n  - https://developer.events.ringcentral.com/external-api/guides/authentication\n- scope: api:data_subscription:write\n  description: required for creating a new subscription\n  sources:\n  - https://developer.events.ringcentral.com/external-api/guides/authentication\n  - openapi/hopin-to-openapi.yml\n- scope: api:data_subscription:read\n  description: null\n  note: listed\
  \ in the docs scope table with no description\n  sources:\n  - https://developer.events.ringcentral.com/external-api/guides/authentication\ndocs: https://developer.events.ringcentral.com/external-api/guides/authentication\nscope_separator: space\n"
source_yaml_url: https://artifacts.apis.io/hopin-to/scopes/hopin-to-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Virtual Events
- Hybrid Events
- Event Management
- Live Streaming
- Video
- Acquired
token_bound: false
token_urls:
- /oauth/token
---
