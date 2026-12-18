---
api_specs:
- filename: hopin-com-openapi.yml
  format: yaml
  label: RingCentral Events External API (formerly Hopin)
  slug: ringcentral-events-external-api-formerly-hopin
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin-com/openapi/hopin-com-openapi.yml
authorization_urls: []
description: ''
docs: https://developer.events.ringcentral.com/external-api/guides/authentication#step-2-request-an-authorization
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hopin Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Hopin publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hopin API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hopin
provider_slug: hopin-com
schemes: []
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
slug: hopin-com-scopes
source_filename: hopin-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://developer.events.ringcentral.com/external-api/guides/authentication\ndocs: https://developer.events.ringcentral.com/external-api/guides/authentication#step-2-request-an-authorization\nscopes:\n- scope: api\n  description: base scope for all calls not otherwise covered by another scope\n  sources: [https://developer.events.ringcentral.com/external-api/guides/authentication]\n- scope: api:data_subscription:write\n  description: required for creating a new subscription\n  sources: [openapi/hopin-com-openapi.yml, https://developer.events.ringcentral.com/external-api/guides/authentication]\n- scope: api:data_subscription:read\n  description: null\n  note: Listed in the docs scope table with no description.\n  sources: [https://developer.events.ringcentral.com/external-api/guides/authentication]\n"
source_yaml_url: https://artifacts.apis.io/hopin-com/scopes/hopin-com-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Events
- Virtual Events
- Hybrid Events
- Webinars
- Event Management
- RingCentral
token_bound: false
token_urls: []
---
