---
api_specs:
- filename: google-cloud-dns-changes-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Changes API
  slug: google-cloud-dns-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-changes-api-openapi.yml
- filename: google-cloud-dns-policies-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Policies API
  slug: google-cloud-dns-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-policies-api-openapi.yml
- filename: google-cloud-dns-locations-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Cloud Dns Locations API
  slug: google-cloud-dns-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-locations-api-openapi.yml
- filename: google-cloud-dns-operations-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Cloud Dns Operations API
  slug: google-cloud-dns-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-operations-api-openapi.yml
- filename: google-cloud-dns-projects-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Cloud Dns Projects API
  slug: google-cloud-dns-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-projects-api-openapi.yml
- filename: google-cloud-dns-dnskeys-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Dns Keys API
  slug: google-cloud-dns-dnskeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-dnskeys-api-openapi.yml
- filename: google-cloud-dns-managedzoneoperations-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Managed Zone Operations API
  slug: google-cloud-dns-managedzoneoperations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-managedzoneoperations-api-openapi.yml
- filename: google-cloud-dns-managedzones-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Managed Zones API
  slug: google-cloud-dns-managedzones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-managedzones-api-openapi.yml
- filename: google-cloud-dns-outboundendpoints-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Outbound Endpoints API
  slug: google-cloud-dns-outboundendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-outboundendpoints-api-openapi.yml
- filename: google-cloud-dns-responsepolicies-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Response Policies API
  slug: google-cloud-dns-responsepolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-responsepolicies-api-openapi.yml
- filename: google-cloud-dns-responsepolicyrules-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Response Policy Rules API
  slug: google-cloud-dns-responsepolicyrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-responsepolicyrules-api-openapi.yml
- filename: google-cloud-dns-resource-record-sets-api-openapi.yml
  format: yaml
  label: Google Cloud DNS Resource Record Sets API
  slug: google-cloud-dns-resource-record-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-dns/openapi/google-cloud-dns-resource-record-sets-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Cloud DNS Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Cloud DNS publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Cloud DNS API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Cloud DNS
provider_slug: google-cloud-dns
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/dns-openapi.yml
scope_count: 2
scope_names:
- https://www.googleapis.com/auth/cloud-platform
- https://www.googleapis.com/auth/ndev.clouddns.readwrite
scopes:
- description: Full access to Google Cloud Platform
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
- description: Full access to Cloud DNS
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/ndev.clouddns.readwrite
slug: google-cloud-dns-scopes
source_filename: google-cloud-dns-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/dns-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/dns-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: Full access to Google Cloud Platform\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dns-openapi.yml\n- scope: https://www.googleapis.com/auth/ndev.clouddns.readwrite\n  description: Full access to Cloud DNS\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/dns-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-dns/scopes/google-cloud-dns-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- DNS
- Domain Names
- Google Cloud
- Name Resolution
- Networking
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
