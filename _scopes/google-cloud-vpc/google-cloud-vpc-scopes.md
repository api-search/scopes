---
api_specs:
- filename: google-cloud-vpc-operations-api-openapi.yml
  format: yaml
  label: Google Cloud VPC Operations API
  slug: google-cloud-vpc-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vpc/openapi/google-cloud-vpc-operations-api-openapi.yml
- filename: google-cloud-vpc-organizations-api-openapi.yml
  format: yaml
  label: Google Cloud VPC Organizations API
  slug: google-cloud-vpc-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vpc/openapi/google-cloud-vpc-organizations-api-openapi.yml
- filename: google-cloud-vpc-projects-api-openapi.yml
  format: yaml
  label: Google Cloud VPC Projects API
  slug: google-cloud-vpc-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vpc/openapi/google-cloud-vpc-projects-api-openapi.yml
- filename: google-cloud-vpc-services-api-openapi.yml
  format: yaml
  label: Google Cloud VPC Services API
  slug: google-cloud-vpc-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-vpc/openapi/google-cloud-vpc-services-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Cloud VPC Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Cloud VPC publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Cloud VPC API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Cloud VPC
provider_slug: google-cloud-vpc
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
- https://www.googleapis.com/auth/compute
scopes:
- description: Full access to Google Cloud Platform resources
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
- description: Manage your Google Compute Engine resources
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/compute
slug: google-cloud-vpc-scopes
source_filename: google-cloud-vpc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: Full access to Google Cloud Platform resources\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.yml\n- scope: https://www.googleapis.com/auth/compute\n  description: Manage your Google Compute Engine resources\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-vpc/scopes/google-cloud-vpc-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Firewall
- Google Cloud
- Networking
- Virtual Networks
- VPC
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
