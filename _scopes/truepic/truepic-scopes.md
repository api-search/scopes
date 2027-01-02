---
api_specs:
- filename: truepic-ai-item-types-api-openapi.yml
  format: yaml
  label: Truepic AI Item Types API
  slug: truepic-ai-item-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-ai-item-types-api-openapi.yml
- filename: truepic-captures-api-openapi.yml
  format: yaml
  label: Truepic Captures API
  slug: truepic-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-captures-api-openapi.yml
- filename: truepic-enrollments-api-openapi.yml
  format: yaml
  label: Truepic Enrollments API
  slug: truepic-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-enrollments-api-openapi.yml
- filename: truepic-general-api-openapi.yml
  format: yaml
  label: Truepic General API
  slug: truepic-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-general-api-openapi.yml
- filename: truepic-inspection-types-api-openapi.yml
  format: yaml
  label: Truepic Inspection Types API
  slug: truepic-inspection-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-inspection-types-api-openapi.yml
- filename: truepic-inspections-api-openapi.yml
  format: yaml
  label: Truepic Inspections API
  slug: truepic-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-inspections-api-openapi.yml
- filename: truepic-landing-pages-api-openapi.yml
  format: yaml
  label: Truepic Landing Pages API
  slug: truepic-landing-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-landing-pages-api-openapi.yml
- filename: truepic-lists-api-openapi.yml
  format: yaml
  label: Truepic Lists API
  slug: truepic-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-lists-api-openapi.yml
- filename: truepic-message-template-sets-api-openapi.yml
  format: yaml
  label: Truepic Message Template Sets API
  slug: truepic-message-template-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-message-template-sets-api-openapi.yml
- filename: truepic-operations-api-openapi.yml
  format: yaml
  label: Truepic Operations API
  slug: truepic-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-operations-api-openapi.yml
- filename: truepic-teams-api-openapi.yml
  format: yaml
  label: Truepic Teams API
  slug: truepic-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-teams-api-openapi.yml
- filename: truepic-text-api-openapi.yml
  format: yaml
  label: Truepic Text API
  slug: truepic-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-text-api-openapi.yml
- filename: truepic-users-api-openapi.yml
  format: yaml
  label: Truepic Users API
  slug: truepic-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-users-api-openapi.yml
- filename: truepic-webhooks-api-openapi.yml
  format: yaml
  label: Truepic Webhooks API
  slug: truepic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-webhooks-api-openapi.yml
- filename: truepic-website-forms-api-openapi.yml
  format: yaml
  label: Truepic Website Forms API
  slug: truepic-website-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-website-forms-api-openapi.yml
- filename: truepic-open-api-api-openapi.yml
  format: yaml
  label: Truepic Open API
  slug: truepic-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-open-api-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Truepic Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Truepic uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://vision-auth.truepic.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Truepic
provider_slug: truepic
schemes:
- description: See `AccessToken` above.
  flows:
  - flow: clientCredentials
    tokenUrl: https://vision-auth.truepic.com/oauth/token
  name: OAuth2ClientCredentials
  source: openapi/truepic-vision-api-v3-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: truepic-scopes
source_filename: truepic-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/truepic-vision-api-v3-api-openapi.yml\nschemes:\n- name: OAuth2ClientCredentials\n  source: openapi/truepic-vision-api-v3-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://vision-auth.truepic.com/oauth/token\n  description: See `AccessToken` above.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/truepic/scopes/truepic-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Photo Authentication
- Video Authentication
- Virtual Inspections
- Fraud Prevention
- Content Provenance
- Insurance
- Lending
token_bound: false
token_urls:
- https://vision-auth.truepic.com/oauth/token
---
