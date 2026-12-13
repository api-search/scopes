---
api_specs:
- filename: google-artifact-registry-projects-api-openapi.yml
  format: yaml
  label: Google Artifact Registry Projects API
  slug: google-artifact-registry-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-artifact-registry/openapi/google-artifact-registry-projects-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Artifact Registry Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Artifact Registry publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Artifact Registry API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Artifact Registry
provider_slug: google-artifact-registry
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-artifact-registry-openapi.yml
scope_count: 1
scope_names:
- https://www.googleapis.com/auth/cloud-platform
scopes:
- description: View and manage Google Cloud data
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
slug: google-artifact-registry-scopes
source_filename: google-artifact-registry-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/google-artifact-registry-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/google-artifact-registry-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: View and manage Google Cloud data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/google-artifact-registry-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-artifact-registry/scopes/google-artifact-registry-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Artifacts
- Containers
- Google Cloud
- Packages
- Registry
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
