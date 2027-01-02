---
api_specs:
- filename: google-cloud-certificate-manager-certificatemaps-api-openapi.yml
  format: yaml
  label: Google Cloud Certificate Manager Certificate Maps API
  slug: google-cloud-certificate-manager-certificatemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-certificate-manager/openapi/google-cloud-certificate-manager-certificatemaps-api-openapi.yml
- filename: google-cloud-certificate-manager-certificates-api-openapi.yml
  format: yaml
  label: Google Cloud Certificate Manager Certificates API
  slug: google-cloud-certificate-manager-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-certificate-manager/openapi/google-cloud-certificate-manager-certificates-api-openapi.yml
- filename: google-cloud-certificate-manager-dnsauthorizations-api-openapi.yml
  format: yaml
  label: Google Cloud Certificate Manager Dns Authorizations API
  slug: google-cloud-certificate-manager-dnsauthorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-certificate-manager/openapi/google-cloud-certificate-manager-dnsauthorizations-api-openapi.yml
- filename: google-cloud-certificate-manager-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Certificate Manager Projects API
  slug: google-cloud-certificate-manager-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-certificate-manager/openapi/google-cloud-certificate-manager-projects-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Cloud Certificate Manager Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Cloud Certificate Manager publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Cloud Certificate Manager API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Cloud Certificate Manager
provider_slug: google-cloud-certificate-manager
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/certificate-manager-api-openapi.yml
scope_count: 1
scope_names:
- https://www.googleapis.com/auth/cloud-platform
scopes:
- description: Full access to Google Cloud
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
slug: google-cloud-certificate-manager-scopes
source_filename: google-cloud-certificate-manager-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/certificate-manager-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/certificate-manager-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: Full access to Google Cloud\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/certificate-manager-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-certificate-manager/scopes/google-cloud-certificate-manager-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Certificate Management
- Certificates
- Load Balancing
- Security
- SSL
- TLS
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
