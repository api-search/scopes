---
api_specs:
- filename: google-cloud-datastream-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Datastream Cloud Datastream Projects API
  slug: google-cloud-datastream-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-datastream/openapi/google-cloud-datastream-projects-api-openapi.yml
- filename: google-cloud-datastream-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Datastream Operations API
  slug: google-cloud-datastream-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-datastream/openapi/google-cloud-datastream-operations-api-openapi.yml
- filename: google-cloud-datastream-streams-api-openapi.yml
  format: yaml
  label: Google Cloud Datastream Streams API
  slug: google-cloud-datastream-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-datastream/openapi/google-cloud-datastream-streams-api-openapi.yml
- filename: google-cloud-datastream-connection-profiles-api-openapi.yml
  format: yaml
  label: Google Cloud Datastream Connection Profiles API
  slug: google-cloud-datastream-connection-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-datastream/openapi/google-cloud-datastream-connection-profiles-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Cloud Datastream Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Cloud Datastream publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Cloud Datastream API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Cloud Datastream
provider_slug: google-cloud-datastream
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-cloud-datastream-openapi.yml
scope_count: 1
scope_names:
- https://www.googleapis.com/auth/cloud-platform
scopes:
- description: Full access to Google Cloud Platform
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
slug: google-cloud-datastream-scopes
source_filename: google-cloud-datastream-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/google-cloud-datastream-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/google-cloud-datastream-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: Full access to Google Cloud Platform\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/google-cloud-datastream-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-datastream/scopes/google-cloud-datastream-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Change Data Capture
- Data Replication
- Google Cloud
- Streaming
- MCP
- Database
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
