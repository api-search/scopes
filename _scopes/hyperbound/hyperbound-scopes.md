---
api_specs:
- filename: hyperbound-activity-api-openapi.yml
  format: yaml
  label: Hyperbound Activity API
  slug: hyperbound-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-activity-api-openapi.yml
- filename: hyperbound-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Calls API
  slug: hyperbound-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-calls-api-openapi.yml
- filename: hyperbound-deals-api-openapi.yml
  format: yaml
  label: Hyperbound Deals API
  slug: hyperbound-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-deals-api-openapi.yml
- filename: hyperbound-learning-modules-api-openapi.yml
  format: yaml
  label: Hyperbound Learning Modules API
  slug: hyperbound-learning-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-learning-modules-api-openapi.yml
- filename: hyperbound-lms-api-openapi.yml
  format: yaml
  label: Hyperbound LMS API
  slug: hyperbound-lms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-lms-api-openapi.yml
- filename: hyperbound-organization-api-openapi.yml
  format: yaml
  label: Hyperbound Organization API
  slug: hyperbound-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-organization-api-openapi.yml
- filename: hyperbound-real-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Real Calls API
  slug: hyperbound-real-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-real-calls-api-openapi.yml
- filename: hyperbound-simulated-calls-api-openapi.yml
  format: yaml
  label: Hyperbound Simulated calls API
  slug: hyperbound-simulated-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-simulated-calls-api-openapi.yml
- filename: hyperbound-users-api-openapi.yml
  format: yaml
  label: Hyperbound Users API
  slug: hyperbound-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbound/openapi/hyperbound-users-api-openapi.yml
authorization_urls:
- https://api.hyperbound.ai/oauth/authorize
description: ''
docs: https://developers.hyperbound.ai/oauth/
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Hyperbound Scopes
name_suffix: OAuth Scopes
note: The OAuth page states "recordings:read is the only scope." Omitting scope on /oauth/authorize means recordings:read.
oauth_evidence: true
overview: 'Hyperbound publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hyperbound API on a user''s behalf.


  Tokens are issued from https://api.hyperbound.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hyperbound
provider_slug: hyperbound
schemes:
- description: OAuth 2.0 authorization code flow with PKCE (S256), for apps the Hyperbound team sets up on request. A workspace Admin approves the connection; see the [OAuth guide](/legacy/oauth).
  flows:
  - authorizationUrl: https://api.hyperbound.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.hyperbound.ai/oauth/token
  name: oauth2
  source: openapi/hyperbound-external-legacy-openapi.yml
scope_count: 1
scope_names:
- recordings:read
scopes:
- description: 'Fetch a call in the workspace by its ID: recording metadata (title, start time, duration, owner name, participant count, privacy) and media URLs.'
  flows:
  - authorizationCode
  scope: recordings:read
slug: hyperbound-scopes
source_filename: hyperbound-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://developers.hyperbound.ai/oauth/\nschemes:\n- name: oauth2\n  source: openapi/hyperbound-external-legacy-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.hyperbound.ai/oauth/authorize\n    tokenUrl: https://api.hyperbound.ai/oauth/token\n  description: OAuth 2.0 authorization code flow with PKCE (S256), for apps the Hyperbound team sets up\n    on request. A workspace Admin approves the connection; see the [OAuth guide](/legacy/oauth).\nscopes:\n- scope: recordings:read\n  description: 'Fetch a call in the workspace by its ID: recording metadata (title, start time, duration,\n    owner name, participant count, privacy) and media URLs.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/hyperbound-external-legacy-openapi.yml\ndocs: https://developers.hyperbound.ai/oauth/\nderived_from: openapi/hyperbound-external-legacy-openapi.yml\nnote: The OAuth page states \"recordings:read\
  \ is the only scope.\" Omitting scope on /oauth/authorize means\n  recordings:read.\n"
source_yaml_url: https://artifacts.apis.io/hyperbound/scopes/hyperbound-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Sales Enablement
- Sales Coaching
- Artificial Intelligence
- Conversational Intelligence
- Roleplay
- Webhooks
token_bound: false
token_urls:
- https://api.hyperbound.ai/oauth/token
---
