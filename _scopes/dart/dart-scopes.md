---
api_specs:
- filename: dart-agent-api-openapi.yml
  format: yaml
  label: Dart Agent API
  slug: dart-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-agent-api-openapi.yml
- filename: dart-attachment-api-openapi.yml
  format: yaml
  label: Dart Attachment API
  slug: dart-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-attachment-api-openapi.yml
- filename: dart-auth-api-openapi.yml
  format: yaml
  label: Dart Auth API
  slug: dart-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-auth-api-openapi.yml
- filename: dart-comment-api-openapi.yml
  format: yaml
  label: Dart Comment API
  slug: dart-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-comment-api-openapi.yml
- filename: dart-config-api-openapi.yml
  format: yaml
  label: Dart Config API
  slug: dart-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-config-api-openapi.yml
- filename: dart-dartboard-api-openapi.yml
  format: yaml
  label: Dart Dartboard API
  slug: dart-dartboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-dartboard-api-openapi.yml
- filename: dart-doc-api-openapi.yml
  format: yaml
  label: Dart Doc API
  slug: dart-doc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-doc-api-openapi.yml
- filename: dart-folder-api-openapi.yml
  format: yaml
  label: Dart Folder API
  slug: dart-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-folder-api-openapi.yml
- filename: dart-help-center-article-api-openapi.yml
  format: yaml
  label: Dart Help center article API
  slug: dart-help-center-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-help-center-article-api-openapi.yml
- filename: dart-skill-api-openapi.yml
  format: yaml
  label: Dart Skill API
  slug: dart-skill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-skill-api-openapi.yml
- filename: dart-task-api-openapi.yml
  format: yaml
  label: Dart Task API
  slug: dart-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-task-api-openapi.yml
- filename: dart-view-api-openapi.yml
  format: yaml
  label: Dart View API
  slug: dart-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-view-api-openapi.yml
- filename: dart-webhook-api-openapi.yml
  format: yaml
  label: Dart Webhook API
  slug: dart-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-webhook-api-openapi.yml
authorization_urls:
- https://app.dartai.com/api/oauth/authorize/
description: ''
docs: https://help.dartai.com/en/articles/12618292-dart-oauth-integration-guide
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Dart Scopes
name_suffix: OAuth Scopes
note: 'Docs: "scope - Space-separated scopes: read and/or write". The docs list exactly the two scopes the spec declares.'
oauth_evidence: true
overview: 'Dart publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dart API on a user''s behalf.


  Tokens are issued from https://app.dartai.com/api/oauth/token/.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dart
provider_slug: dart
schemes:
- flows:
  - authorizationUrl: https://app.dartai.com/api/oauth/authorize/
    flow: authorizationCode
    tokenUrl: https://app.dartai.com/api/oauth/token/
  name: oauth2
  source: openapi/dart-openapi.yml
scope_count: 2
scope_names:
- read
- write
scopes:
- description: View your Dart data
  flows:
  - authorizationCode
  scope: read
- description: Change your Dart data
  flows:
  - authorizationCode
  scope: write
slug: dart-scopes
source_filename: dart-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://help.dartai.com/en/articles/12618292-dart-oauth-integration-guide\nschemes:\n- name: oauth2\n  source: openapi/dart-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.dartai.com/api/oauth/authorize/\n    tokenUrl: https://app.dartai.com/api/oauth/token/\nscopes:\n- scope: read\n  description: View your Dart data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dart-openapi.yml\n- scope: write\n  description: Change your Dart data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dart-openapi.yml\ndocs: https://help.dartai.com/en/articles/12618292-dart-oauth-integration-guide\nderived_from: openapi/dart-openapi.yml\nnote: 'Docs: \"scope - Space-separated scopes: read and/or write\". The docs list exactly\n  the two scopes the spec declares.'\n"
source_yaml_url: https://artifacts.apis.io/dart/scopes/dart-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- Project Management
- Artificial Intelligence
- AI Agents
- Task Management
- Productivity
- Collaboration
token_bound: false
token_urls:
- https://app.dartai.com/api/oauth/token/
---
