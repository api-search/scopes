---
api_specs:
- filename: fourthline-aml-api-openapi.yml
  format: yaml
  label: AML API
  slug: aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-aml-api-openapi.yml
- filename: fourthline-webhooks-api-openapi.yml
  format: yaml
  label: Webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-webhooks-api-openapi.yml
- filename: fourthline-authentication-api-openapi.yml
  format: yaml
  label: Fourthline Authentication API
  slug: fourthline-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-authentication-api-openapi.yml
- filename: fourthline-client-data-documents-api-openapi.yml
  format: yaml
  label: Fourthline Client Data & Documents API
  slug: fourthline-client-data-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-client-data-documents-api-openapi.yml
- filename: fourthline-qualified-electronic-signature-api-openapi.yml
  format: yaml
  label: Fourthline Qualified Electronic Signature API
  slug: fourthline-qualified-electronic-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-qualified-electronic-signature-api-openapi.yml
- filename: fourthline-reports-api-openapi.yml
  format: yaml
  label: Fourthline Reports API
  slug: fourthline-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-reports-api-openapi.yml
- filename: fourthline-screening-monitoring-api-openapi.yml
  format: yaml
  label: Fourthline Screening & Monitoring API
  slug: fourthline-screening-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-screening-monitoring-api-openapi.yml
- filename: fourthline-sensitivity-list-api-openapi.yml
  format: yaml
  label: Fourthline Sensitivity List API
  slug: fourthline-sensitivity-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-sensitivity-list-api-openapi.yml
- filename: fourthline-statuses-api-openapi.yml
  format: yaml
  label: Fourthline Statuses API
  slug: fourthline-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-statuses-api-openapi.yml
- filename: fourthline-test-outcome-api-openapi.yml
  format: yaml
  label: Fourthline Test Outcome API
  slug: fourthline-test-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-test-outcome-api-openapi.yml
- filename: fourthline-workflow-execution-api-openapi.yml
  format: yaml
  label: Fourthline Workflow Execution API
  slug: fourthline-workflow-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-workflow-execution-api-openapi.yml
- filename: fourthline-workflow-setup-api-openapi.yml
  format: yaml
  label: Fourthline Workflow Setup API
  slug: fourthline-workflow-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-workflow-setup-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Fourthline Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Fourthline uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://example.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fourthline
provider_slug: fourthline
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://example.com/token
  name: sec0
  source: openapi/fourthline-webhooks-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: fourthline-scopes
source_filename: fourthline-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: none\nsource: openapi/fourthline-webhooks-api-openapi.yml\nschemes:\n- name: sec0\n  source: openapi/fourthline-webhooks-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://example.com/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/fourthline/scopes/fourthline-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Identity
- Verification
- KYC
- AML
- Fintech
token_bound: false
token_urls:
- https://example.com/token
---
