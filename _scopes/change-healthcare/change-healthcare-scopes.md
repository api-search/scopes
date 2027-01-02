---
api_specs:
- filename: overview
  format: yaml
  label: Change Healthcare Medical Network API
  slug: change-healthcare-api
  spec_type: Postman
  url: https://www.postman.com/changehealthcare-cdp-dev/workspace/change-healthcare-medical-network-apis/overview
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Change Healthcare Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Change Healthcare publishes 5 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Change Healthcare API on a user''s behalf.


  Tokens are issued from https://sandbox-apigw.optum.com/apip/auth/sntl/v1/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Change Healthcare
provider_slug: change-healthcare
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://sandbox-apigw.optum.com/apip/auth/sntl/v1/token
  name: OAuth_2.0
  source: openapi/change-healthcare-openapi-generated.yml
scope_count: 5
scope_names:
- broker-read-token
- email
- idp
- openid
- profile
scopes:
- description: ''
  flows:
  - clientCredentials
  scope: broker-read-token
- description: ''
  flows:
  - clientCredentials
  scope: email
- description: ''
  flows:
  - clientCredentials
  scope: idp
- description: ''
  flows:
  - clientCredentials
  scope: openid
- description: ''
  flows:
  - clientCredentials
  scope: profile
slug: change-healthcare-scopes
source_filename: change-healthcare-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/change-healthcare-openapi-generated.yml\nschemes:\n- name: OAuth_2.0\n  source: openapi/change-healthcare-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://sandbox-apigw.optum.com/apip/auth/sntl/v1/token\nscopes:\n- scope: broker-read-token\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/change-healthcare-openapi-generated.yml\n- scope: email\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/change-healthcare-openapi-generated.yml\n- scope: idp\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/change-healthcare-openapi-generated.yml\n- scope: openid\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/change-healthcare-openapi-generated.yml\n- scope: profile\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/change-healthcare-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/change-healthcare/scopes/change-healthcare-scopes.yml
summary_line: 5 scopes · clientCredentials
tags:
- Healthcare
- Technology
- Analytics
- EDI
- Claims
- Eligibility
- Clearinghouse
- Revenue Cycle Management
- Prior Authorization
token_bound: false
token_urls:
- https://sandbox-apigw.optum.com/apip/auth/sntl/v1/token
---
