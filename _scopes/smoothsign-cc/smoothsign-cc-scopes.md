---
api_specs:
- filename: smoothsign-cc-documents-api-openapi.yml
  format: yaml
  label: SmoothSign Documents API
  slug: smoothsign-cc-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoothsign-cc/openapi/smoothsign-cc-documents-api-openapi.yml
authorization_urls:
- https://smoothsign.cc/api/public/ai/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SmoothSign Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SmoothSign publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SmoothSign API on a user''s behalf.


  Tokens are issued from https://smoothsign.cc/api/public/ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SmoothSign
provider_slug: smoothsign-cc
schemes:
- flows:
  - authorizationUrl: https://smoothsign.cc/api/public/ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://smoothsign.cc/api/public/ai/oauth/token
  name: oauth
  source: openapi/smoothsign-cc-openapi.yml
scope_count: 1
scope_names:
- documents
scopes:
- description: Send documents for signing and read your documents
  flows:
  - authorizationCode
  scope: documents
slug: smoothsign-cc-scopes
source_filename: smoothsign-cc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/smoothsign-cc-openapi.yml\nschemes:\n- name: oauth\n  source: openapi/smoothsign-cc-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://smoothsign.cc/api/public/ai/oauth/authorize\n    tokenUrl: https://smoothsign.cc/api/public/ai/oauth/token\nscopes:\n- scope: documents\n  description: Send documents for signing and read your documents\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/smoothsign-cc-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/smoothsign-cc/scopes/smoothsign-cc-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Digital Signing
- Email Signing
- SMS Verification
token_bound: false
token_urls:
- https://smoothsign.cc/api/public/ai/oauth/token
---
