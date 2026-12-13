---
api_specs:
- filename: bouygues-telecom-checkeligibilityforportability-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Eligibility For Portability API
  slug: bouygues-telecom-checkeligibilityforportability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkeligibilityforportability-api-openapi.yml
- filename: bouygues-telecom-checkemailaddress-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Email Address API
  slug: bouygues-telecom-checkemailaddress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkemailaddress-api-openapi.yml
- filename: bouygues-telecom-checkiban-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Iban API
  slug: bouygues-telecom-checkiban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkiban-api-openapi.yml
- filename: bouygues-telecom-createcustomeraccount-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Create Customer Account API
  slug: bouygues-telecom-createcustomeraccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-createcustomeraccount-api-openapi.yml
- filename: bouygues-telecom-customer-management-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Customer Management API
  slug: bouygues-telecom-customer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-customer-management-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Bouygues Telecom Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Bouygues Telecom uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://oauth2.bouyguestelecom.fr/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bouygues Telecom
provider_slug: bouygues-telecom
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://oauth2.bouyguestelecom.fr/token
  name: checkEmailAddress_auth
  source: openapi/bouygues-telecom-check-email-address-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://oauth2.bouyguestelecom.fr/token
  name: checkIban_auth
  source: openapi/bouygues-telecom-check-iban-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://oauth2.bouyguestelecom.fr/token
  name: checkEligibilityForPortability_auth
  source: openapi/bouygues-telecom-check-portability-openapi.yml
- flows:
  - flow: clientCredentials
    tokenUrl: https://oauth2.bouyguestelecom.fr/token
  name: createCustomerAccount_auth
  source: openapi/bouygues-telecom-create-customer-account-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: bouygues-telecom-scopes
source_filename: bouygues-telecom-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: none\nsource: openapi/bouygues-telecom-check-email-address-openapi.yml, openapi/bouygues-telecom-check-iban-openapi.yml,\n  openapi/bouygues-telecom-check-portability-openapi.yml, openapi/bouygues-telecom-create-customer-account-openapi.yml\nschemes:\n- name: checkEmailAddress_auth\n  source: openapi/bouygues-telecom-check-email-address-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://oauth2.bouyguestelecom.fr/token\n- name: checkIban_auth\n  source: openapi/bouygues-telecom-check-iban-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://oauth2.bouyguestelecom.fr/token\n- name: checkEligibilityForPortability_auth\n  source: openapi/bouygues-telecom-check-portability-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://oauth2.bouyguestelecom.fr/token\n- name: createCustomerAccount_auth\n  source: openapi/bouygues-telecom-create-customer-account-openapi.yml\n  flows:\n  - flow:\
  \ clientCredentials\n    tokenUrl: https://oauth2.bouyguestelecom.fr/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/bouygues-telecom/scopes/bouygues-telecom-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Telecommunications
- Mobile
- Internet Service Provider
- France
- Customer Management
token_bound: false
token_urls:
- https://oauth2.bouyguestelecom.fr/token
---
