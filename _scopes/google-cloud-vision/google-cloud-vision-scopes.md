---
api_specs:
- filename: google-cloud-vision-files-api-openapi.yml
  format: yaml
  label: Google Cloud Vision Files API
  slug: google-cloud-vision-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vision/openapi/google-cloud-vision-files-api-openapi.yml
- filename: google-cloud-vision-images-api-openapi.yml
  format: yaml
  label: Google Cloud Vision Images API
  slug: google-cloud-vision-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vision/openapi/google-cloud-vision-images-api-openapi.yml
- filename: google-cloud-vision-locations-api-openapi.yml
  format: yaml
  label: Google Cloud Vision Cloud Vision Locations API
  slug: google-cloud-vision-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vision/openapi/google-cloud-vision-locations-api-openapi.yml
- filename: google-cloud-vision-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Vision Cloud Vision Operations API
  slug: google-cloud-vision-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vision/openapi/google-cloud-vision-operations-api-openapi.yml
- filename: google-cloud-vision-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Vision Cloud Vision Projects API
  slug: google-cloud-vision-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vision/openapi/google-cloud-vision-projects-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Cloud Vision Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Cloud Vision publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Cloud Vision API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Cloud Vision
provider_slug: google-cloud-vision
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/openapi.yml
scope_count: 2
scope_names:
- https://www.googleapis.com/auth/cloud-platform
- https://www.googleapis.com/auth/cloud-vision
scopes:
- description: Full access to Google Cloud Platform resources
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
- description: Manage your Google Cloud Vision resources
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-vision
slug: google-cloud-vision-scopes
source_filename: google-cloud-vision-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: Full access to Google Cloud Platform resources\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.yml\n- scope: https://www.googleapis.com/auth/cloud-vision\n  description: Manage your Google Cloud Vision resources\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-vision/scopes/google-cloud-vision-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Computer Vision
- Google Cloud
- Image Analysis
- Machine Learning
- OCR
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
