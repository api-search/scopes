---
api_specs:
- filename: granola-inbox-messages-api-openapi.yml
  format: yaml
  label: Granola Inbox Messages API
  slug: granola-inbox-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-inbox-messages-api-openapi.yml
- filename: granola-inboxes-api-openapi.yml
  format: yaml
  label: Granola Inboxes API
  slug: granola-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-inboxes-api-openapi.yml
- filename: granola-analytics-api-openapi.yml
  format: yaml
  label: Granola Analytics API
  slug: granola-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-analytics-api-openapi.yml
- filename: granola-audit-api-openapi.yml
  format: yaml
  label: Granola Audit API
  slug: granola-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-audit-api-openapi.yml
- filename: granola-folders-api-openapi.yml
  format: yaml
  label: Granola Folders API
  slug: granola-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-folders-api-openapi.yml
- filename: granola-legal-holds-api-openapi.yml
  format: yaml
  label: Granola Legal Holds API
  slug: granola-legal-holds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-legal-holds-api-openapi.yml
- filename: granola-notes-api-openapi.yml
  format: yaml
  label: Granola Notes API
  slug: granola-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-notes-api-openapi.yml
- filename: granola-spaces-api-openapi.yml
  format: yaml
  label: Granola Spaces API
  slug: granola-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-spaces-api-openapi.yml
- filename: granola-transcript-imports-api-openapi.yml
  format: yaml
  label: Granola Transcript Imports API
  slug: granola-transcript-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-transcript-imports-api-openapi.yml
- filename: granola-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Granola Webhook Endpoints API
  slug: granola-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-webhook-endpoints-api-openapi.yml
- filename: granola-trigger-inbox-api-api-openapi.yml
  format: yaml
  label: Granola Trigger Inbox API
  slug: granola-trigger-inbox-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/granola/openapi/granola-trigger-inbox-api-api-openapi.yml
authorization_urls:
- https://zapier.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Granola Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Granola publishes 1 OAuth 2.0 scope via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Granola API on a user''s behalf.


  Tokens are issued from https://zapier.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Granola
provider_slug: granola
schemes:
- description: OAuth 2.0 authentication.
  flows:
  - authorizationUrl: https://zapier.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://zapier.com/oauth/token
  - flow: clientCredentials
    tokenUrl: https://zapier.com/oauth/token
  name: OAuth
  source: openapi/granola-inbox-messages-api-openapi.yml
- description: OAuth 2.0 authentication.
  flows:
  - authorizationUrl: https://zapier.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://zapier.com/oauth/token
  - flow: clientCredentials
    tokenUrl: https://zapier.com/oauth/token
  name: OAuth
  source: openapi/granola-inboxes-api-openapi.yml
- description: OAuth 2.0 authentication.
  flows:
  - authorizationUrl: https://zapier.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://zapier.com/oauth/token
  - flow: clientCredentials
    tokenUrl: https://zapier.com/oauth/token
  name: OAuth
  source: openapi/granola-trigger-inbox-api-api-openapi.yml
scope_count: 1
scope_names:
- external
scopes:
- description: Scope that gives access to all Public APIs
  flows:
  - authorizationCode
  - clientCredentials
  scope: external
slug: granola-scopes
source_filename: granola-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/granola-inbox-messages-api-openapi.yml, openapi/granola-inboxes-api-openapi.yml,\n  openapi/granola-trigger-inbox-api-api-openapi.yml\nschemes:\n- name: OAuth\n  source: openapi/granola-inbox-messages-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://zapier.com/oauth/authorize\n    tokenUrl: https://zapier.com/oauth/token\n  - flow: clientCredentials\n    tokenUrl: https://zapier.com/oauth/token\n  description: OAuth 2.0 authentication.\n- name: OAuth\n  source: openapi/granola-inboxes-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://zapier.com/oauth/authorize\n    tokenUrl: https://zapier.com/oauth/token\n  - flow: clientCredentials\n    tokenUrl: https://zapier.com/oauth/token\n  description: OAuth 2.0 authentication.\n- name: OAuth\n  source: openapi/granola-trigger-inbox-api-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl:\
  \ https://zapier.com/oauth/authorize\n    tokenUrl: https://zapier.com/oauth/token\n  - flow: clientCredentials\n    tokenUrl: https://zapier.com/oauth/token\n  description: OAuth 2.0 authentication.\nscopes:\n- scope: external\n  description: Scope that gives access to all Public APIs\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/granola-inbox-messages-api-openapi.yml\n  - openapi/granola-inboxes-api-openapi.yml\n  - openapi/granola-trigger-inbox-api-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/granola/scopes/granola-scopes.yml
summary_line: 1 scope · authorizationCode/clientCredentials
tags:
- Artificial Intelligence
- Meeting Notes
- Transcription
- Productivity
- MCP
- Zapier
- Business
- Enterprise
token_bound: false
token_urls:
- https://zapier.com/oauth/token
---
