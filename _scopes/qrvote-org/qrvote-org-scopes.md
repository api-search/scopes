---
api_specs:
- filename: qrvote-org-admin-api-openapi.yml
  format: yaml
  label: QRvote Admin API
  slug: qrvote-org-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-admin-api-openapi.yml
- filename: qrvote-org-c-api-openapi.yml
  format: yaml
  label: QRvote C API
  slug: qrvote-org-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-c-api-openapi.yml
- filename: qrvote-org-health-api-openapi.yml
  format: yaml
  label: QRvote Health API
  slug: qrvote-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-health-api-openapi.yml
authorization_urls:
- https://qrvote.org/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: QRvote Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'QRvote publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the QRvote API on a user''s behalf.


  Tokens are issued from https://qrvote.org/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: QRvote
provider_slug: qrvote-org
schemes:
- description: Sign in as the organizer (OAuth 2.1 with PKCE; clients register themselves at https://qrvote.org/oauth/register or use a Client ID Metadata Document). The organizer picks which contests and Read or Manage at https://qrvote.org/connect. Tokens work on the operations documented here, for those contests only. See https://qrvote.org/auth.md
  flows:
  - authorizationUrl: https://qrvote.org/authorize
    flow: authorizationCode
    tokenUrl: https://qrvote.org/oauth/token
  name: signIn
  source: openapi/qrvote-org-openapi.json
scope_count: 2
scope_names:
- manage
- read
scopes:
- description: Also change settings, end voting, add entries and run a live quiz
  flows:
  - authorizationCode
  scope: manage
- description: Read results, entries, responses and exports
  flows:
  - authorizationCode
  scope: read
slug: qrvote-org-scopes
source_filename: qrvote-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qrvote-org-openapi.json\nschemes:\n- name: signIn\n  source: openapi/qrvote-org-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://qrvote.org/authorize\n    tokenUrl: https://qrvote.org/oauth/token\n  description: Sign in as the organizer (OAuth 2.1 with PKCE; clients register themselves at\n    https://qrvote.org/oauth/register or use a Client ID Metadata Document). The organizer picks\n    which contests and Read or Manage at https://qrvote.org/connect. Tokens work on the operations\n    documented here, for those contests only. See https://qrvote.org/auth.md\nscopes:\n- scope: manage\n  description: Also change settings, end voting, add entries and run a live quiz\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrvote-org-openapi.json\n- scope: read\n  description: Read results, entries, responses and exports\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrvote-org-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/qrvote-org/scopes/qrvote-org-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- QR Codes
- Voting
- Surveys
- Quizzes
- Scavenger Hunts
- Free
token_bound: false
token_urls:
- https://qrvote.org/oauth/token
---
